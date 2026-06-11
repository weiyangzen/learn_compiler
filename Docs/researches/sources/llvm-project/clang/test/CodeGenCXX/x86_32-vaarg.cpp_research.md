# Research: sources/llvm-project/clang/test/CodeGenCXX/x86_32-vaarg.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/x86_32-vaarg.cpp`
Purpose: verify `__builtin_va_arg` lowering for empty and “sort of empty” aggregates on i386. Important symbols are `empty`, `SortOfEmpty`, and the two vararg test functions. Dependencies are i386 varargs lowering and the rule that these types effectively consume no runtime vararg payload here. Study note: both functions do `va_start` and return without advancing/reading useful payload, which is the ABI property being locked in.
