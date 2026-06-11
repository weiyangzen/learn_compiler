# Research: sources/llvm-project/clang/test/FixIt/fixit.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit.c`
Purpose: broad C fix-it corpus for pedantic/GNU-extension cleanups. Symbols/config: `_Complex`, designated initializers, implicit-int parameters, missing punctuation, tag-qualifier fixes, unused labels, accidental commas, missing semicolons, malformed `visibility`. Deps/integration: parser, Sema, warning-to-fixit pipeline. Risks/study: many independent rewrites in one file; useful for end-to-end “fix then compile cleanly” coverage.
