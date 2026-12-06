# AGENTS.md

## Project overview

This repository is an Astro static site for an Indian philosophy knowledge base. It presents a structured index of philosophical topics and individual Sanskrit term entries, with particular depth in Advaita Vedānta and connections to related traditions.

The site uses Astro pages, layouts, and components; Markdown content collections; TypeScript; and Tailwind CSS through Vite. The master index at `src/content/kb/indianphilosophykb.md` is also the source of truth for the part, category, and term navigation hierarchy. `src/data/categoryMap.ts` parses that hierarchy for navigation and term context.

Preserve this architecture and its content-driven organization unless asked to change them. Prefer extending existing components, layouts, parsers, and styles over adding dependencies or parallel systems.

## Repository map

- `src/content/kb/`: master knowledge-base Markdown index.
- `src/content/terms/`: individual term entries, one Markdown file per term.
- `src/content.config.ts`: Astro collection loaders and frontmatter schemas.
- `src/data/categoryMap.ts`: parses the master index into navigation categories and ordered term slugs.
- `src/pages/`: Astro routes; `index.astro` renders the overview and `terms/[slug].astro` handles term pages.
- `src/layouts/`: shared page shells, including the base, home, and term layouts.
- `src/components/`: shared interface elements such as navigation, sidebars, search, theme toggle, and footer.
- `src/styles/global.css`: global styles.
- `public/`: static assets served directly by the site.
- `astro.config.mjs`, `tailwind.config.mjs`, `tsconfig.json`: framework, styling, and TypeScript configuration.
- `.github/workflows/deploy.yml`: GitHub Pages build and deployment workflow.
- `README.md`: setup, development, build, and preview instructions.

## Development conventions

- Follow the existing Astro and TypeScript patterns in the surrounding files.
- Keep site structure and navigation data-driven from the master index. When changing its headings or term links, inspect how `categoryMap.ts`, sidebar links, and generated routes depend on them.
- Keep term slugs aligned across Markdown filenames and links. Preserve existing IDs and URL behavior when editing headings or categories.
- Use the existing TypeScript path aliases where they fit: `@/`, `@components/`, `@layouts/`, `@data/`, and `@content/`.
- Keep shared UI behavior in existing components or layouts when appropriate; avoid duplicating global behavior across pages.
- No formatter or linting convention beyond the available TypeScript check was verified. Do not assume a formatter is configured.

## Content conventions

- The master index uses Markdown headings to define the hierarchy: `## Part N: ...` for parts and `### ...` for categories. Local links to `.md` files identify terms within a category.
- Keep the index hierarchy, its local term links, and files under `src/content/terms/` consistent. Check for duplicate or missing slugs when changing this structure.
- Term entries are Markdown files with YAML frontmatter. The schema in `src/content.config.ts` accepts optional `title`, `devanagari`, `iast`, `lastUpdated`, and `summary`; `aliases` is an array that defaults to empty. Additional frontmatter fields are allowed by the current schema.
- Preserve established transliteration, diacritic, Devanagari, and cross-linking practices in nearby entries. Use the repository’s existing editorial style and terminology rather than imposing a new style.
- The README describes the master index and term collection, but content-specific editorial rules such as citation style or a required term-entry outline were not verified. Follow comparable entries when editing content.

## Design and accessibility

- Extend existing Astro components and the global stylesheet before introducing new UI patterns or dependencies.
- The site already supports light and dark themes, responsive layouts, side navigation, and term-page navigation. Preserve these behaviors when changing shared layout or styles.
- Use the existing Tailwind theme and class-based dark mode configuration where applicable.
- Keep interactive elements semantic and usable with a keyboard; preserve clear labels, focus behavior, and readable contrast. Check both theme modes and narrow layouts for UI changes.
- No separate design system or automated accessibility check was found during inspection.

## Build and deployment

The README documents Node.js 18.14.1 or higher and these commands:

- `npm install`: install dependencies.
- `npm run dev`: start the development server at port 4321.
- `npm run build`: generate the production site in `dist/`.
- `npm run preview`: preview the production build.
- `npm run lint`: run `tsc --noEmit`.

The GitHub Actions workflow deploys pushes to `main` and manual runs to GitHub Pages. It uses Node.js 24, `npm ci`, `npm run build`, and the Pages artifact/deploy actions. Keep the configured site base path in `astro.config.mjs` in mind when changing internal URLs or deployment behavior.

## Git practices

- Before editing, inspect `git status` and preserve unrelated user changes.
- Review the final diff for scope, generated files, and unintended changes before reporting completion.
- Avoid committing, rewriting history, or changing deployment settings unless explicitly requested.
- The repository ignores `node_modules/`, `dist/`, `.astro/`, and environment files other than `.env.example`; do not add generated output or secrets.

## Working with Codex

- Inspect the relevant implementation and nearby examples before changing code or content.
- Trace dependencies when editing the master index, category parser, routes, shared layouts, or navigation components.
- Make the smallest change that satisfies the request and retain existing architectural decisions.
- Do not add dependencies, abstractions, or configuration without a concrete need.
- After changes, summarize what changed and report the checks actually run, including any failures or unverified behavior.