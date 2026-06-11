# Research: sources/llvm-project/clang/test/Frontend/embed-bitcode-noopt.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/embed-bitcode-noopt.c`
Purpose: ensures direct `cc1 -fembed-bitcode=all` embeds pre-optimization bitcode and command-line options. Symbols/config: `bar` always_inline, `foo`, `.llvmbc`, `.llvmcmd`, `-O2`. Deps/integration: object section embedding. Risks/study: embedded IR must reflect frontend stage, not optimized output.
