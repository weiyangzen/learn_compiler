# Research: sources/llvm-project/clang/test/Layout/aix-virtual-function-and-base-with-double.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/aix-virtual-function-and-base-with-double.cpp`
Purpose: AIX record-layout suite for classes with virtual tables, `double` members, inheritance, virtual inheritance, and packing/alignment tweaks. Important symbols: `test1::A/B/C`, `test2::A/B/C`, with vtable pointers and virtual bases. Integration: validates ABI object layout, especially vptr placement versus double alignment on 32/64-bit AIX. Risks/study: this is core ABI coverage; virtual-base `nvsize`/`nvalign` differences are the main study targets.
