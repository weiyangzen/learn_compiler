# Research: sources/llvm-project/clang/test/Format/dry-run-alias.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Format/dry-run-alias.cpp`
Purpose: confirms `-n` alias warns instead of editing. Symbols/config: `-i -n`, stderr grep for “code should be clang-formatted”. Deps/integration: dry-run diagnostics. Risks/study: command-line aliases should stay equivalent.
