# Research: sources/llvm-project/clang/test/Frontend/backend-attribute-error-warning-optimize.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/backend-attribute-error-warning-optimize.c`
Purpose: tests backend-triggered `error` attribute diagnostics under optimization, including cleanup attribute use. Symbols/config: `foo`, `bar`, `cleaner_function`, `gnu::cleanup`, `x()` folding. Deps/integration: optimizer/codegen path, not just Sema. Risks/study: indirect-call case remains unsupported and documented.
