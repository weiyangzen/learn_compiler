# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ptr-to-member-function.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ptr-to-member-function.cpp`
Covers target-dependent size encoding for pointer-to-member-function types, including incomplete-class pointer-to-pointer cases, on Darwin x64 versus Win32 x64. It lives at the ABI/debug-type boundary, with risk around size omission or mis-sizing of member-function pointers.
