# Research: sources/llvm-project/clang/test/Frontend/Inputs/dashE/dashE.h

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/Inputs/dashE/dashE.h`
Purpose: fixture for `-E -fkeep-system-includes` behavior. Symbols/config: `dashE_1`, include `<a.h>`, `dashE_2`. Deps/integration: used by `dashE-sysincludes.cpp`. Risks/study: mixes local body with system include passthrough.
