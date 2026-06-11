# Research: sources/llvm-project/clang/test/CodeGenCXX/bitfield.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/bitfield.cpp`
Comprehensive bitfield codegen test spanning endianness, padding widening, zero-width separators, unions, virtual bases, and C++ memory-model constraints. Namespaces `N0`–`N7` isolate scenarios, and checks validate both dumped `CGBitFieldInfo` and generated IR masks/shifts/load widths on x86_64 vs PPC64. This is central regression coverage for Clang’s bitfield access strategy; the main study notes are where widening is allowed (`N2`, `N3`, `N5`) versus forbidden (`N1`, `N4`, `N6`, `N7`) due to adjacent storage, inheritance, or zero-length bitfield partitions.
