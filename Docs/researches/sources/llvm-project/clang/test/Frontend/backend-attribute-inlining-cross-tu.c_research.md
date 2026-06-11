# Research: sources/llvm-project/clang/test/Frontend/backend-attribute-inlining-cross-tu.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/backend-attribute-inlining-cross-tu.c`
Purpose: tests inlining-chain diagnostics across header/source boundaries for warning/error attributes. Symbols/config: split-file `overflow.h` and `main.c`, `check_write/read/both`, `-fdiagnostics-show-inlining-chain`. Deps/integration: optimizer inlining plus diagnostic chain reconstruction. Risks/study: without debug info, fallback note should guide users toward `-gline-directives-only`.
