# Research: sources/llvm-project/clang/test/Driver/windows-exceptions.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/windows-exceptions.cpp`
Matrix test for default Windows exception/unwind models across MSVC and MinGW on x86, x64, ARM, and AArch64. Important outputs are absence/presence of `-exception-model=dwarf|seh` and `-funwind-tables=2`; this directly affects ABI and EH personality selection.
