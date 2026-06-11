# Research: sources/llvm-project/clang/test/Frontend/custom-diag-werror-interaction.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/custom-diag-werror-interaction.c`
Purpose: ensures custom MC/DC coverage warning can be downgraded under `-Werror` via `-Wno-error=pgo-coverage`. Symbols/config: `-fprofile-instrument=clang -fcoverage-mcdc`, boolean expression with 3 conditions. Deps/integration: coverage instrumentation diagnostics. Risks/study: custom diagnostic groups must obey generic warning controls.
