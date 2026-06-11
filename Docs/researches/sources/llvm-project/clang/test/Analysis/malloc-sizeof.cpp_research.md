# Research: sources/llvm-project/clang/test/Analysis/malloc-sizeof.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc-sizeof.cpp`
- Purpose: C++ coverage for `unix.MallocSizeof`, especially with `static_cast`.
- Key configuration: `unix.MallocSizeof`.
- Important symbols: `foo()` mismatching `malloc(sizeof(int))` to `A*`, and `bar()` contrasting `A*` vs `A**` with `sizeof(void*)`.
- Dependencies: `stddef.h`.
- Integration role: ensures C++ casts and pointer-depth compatibility use the same checker logic as C.
- Risks/study notes: concise but useful for confirming `sizeof(void*)` is treated as compatible only for pointer-to-pointer destinations.
