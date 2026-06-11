# Research: sources/llvm-project/clang/test/Frontend/ast-main.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/ast-main.c`
Purpose: compares IR from source vs emitted AST for a simple C main. Symbols/config: `SDKROOT="/"`, `grep -v DIFile`, `diff`. Deps/integration: AST round-trip without debug-path noise. Risks/study: output equivalence is exact except for stripped debug file metadata.
