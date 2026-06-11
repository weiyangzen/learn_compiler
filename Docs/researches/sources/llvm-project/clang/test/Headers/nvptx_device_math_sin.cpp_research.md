# Research: sources/llvm-project/clang/test/Headers/nvptx_device_math_sin.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_sin.cpp`
- Purpose: C++ version of the slow/fast sin selection test.
- Notes: It verifies the same backend choice while also checking C++ `noundef`/fast-math IR attributes; risk is wrapper choice drifting between C and C++.
