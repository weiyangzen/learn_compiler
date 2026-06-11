# Research: sources/llvm-project/clang/test/PCH/pragma-ms_struct.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pragma-ms_struct.cpp`
Purpose: verifies persistence of `#pragma ms_struct on` across PCH boundaries on Darwin/i386. The key effect is checked via `static_assert(sizeof(SOffH) == 4, sizeof(SOnH) == 8, sizeof(SOnC) == 8)`, proving the pragma from the PCH still affects later struct layout. Integration role is layout-affecting pragma state.
