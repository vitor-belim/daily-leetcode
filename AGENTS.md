<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

- the `any` type is explicitly forbidden
- prefer `const` over `let` for variables that don't need to be reassigned
- no inline/anonymous object types: declare props, return shapes, and record value shapes as named interfaces (e.g. `DifficultyBadgeProps`, `LatestDailies`), exported when other modules need them
- fields taking one of a closed set of strings are string enums, not string-literal unions (e.g. `Difficulty`, `SolutionStatus` in `lib/types.ts`); enum values must match the strings stored in `data/` JSON so the committed archive keeps type-checking
- use enum members everywhere instead of raw strings — comparisons, styling maps, test fixtures
- type checking is maximally strict: `tsconfig.json` enables every strictness flag beyond `strict` (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noUnusedLocals`, ...) — never loosen these or work around them with assertions; handle the `undefined` cases they surface
- no inline `//` or block comments in source files; every `lib/` function carries a JSDoc block stating its purpose, `@param` inputs, and `@returns`/`@throws` outputs — rationale that used to live in comments belongs in JSDoc (for lib) or the READMEs (for scripts/config)
- exception: comments ARE acceptable in `*.test.ts` files when they describe what is actually being tested (fixture intent, why an assertion holds)

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
