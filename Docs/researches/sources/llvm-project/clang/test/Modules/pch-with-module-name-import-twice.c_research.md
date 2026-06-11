# Research: sources/llvm-project/clang/test/Modules/pch-with-module-name-import-twice.c

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/pch-with-module-name-import-twice.c`
Purpose: checks that a header already captured in a PCH for `-fmodule-name=Mod` is not re-included when the TU imports it again. Key pieces are the tiny module map, `pch.h` importing `Mod.h`, and `tu.c` re-importing `Mod.h` with `expected-no-diagnostics`. Integration role is header ownership/idempotence for module-name-driven builds; risk is duplicate parsing or duplicate decl emission.
