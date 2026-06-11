# Research: sources/llvm-project/clang/test/Frontend/Inputs/dashE/sys/a.h

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/Inputs/dashE/sys/a.h`
Purpose: nested system-include fixture. Symbols/config: `a_1`, include `<b.h>`, `a_2`. Deps/integration: system include chain for preprocessing tests. Risks/study: ensures transitive system includes stay unexpanded when requested.
