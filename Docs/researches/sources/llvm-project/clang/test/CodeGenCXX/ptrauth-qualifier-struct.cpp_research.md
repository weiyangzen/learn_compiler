# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-qualifier-struct.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-qualifier-struct.cpp`
Tests `__ptrauth`-qualified data members in structs: address-discriminated members (`SA`) require resigning during copy/move special members, while nondiscriminated members (`SI`) can use `memcpy`. It also shows `trivial_abi` does not make such aggregates pass-by-value when ptrauth semantics require indirect passing.
