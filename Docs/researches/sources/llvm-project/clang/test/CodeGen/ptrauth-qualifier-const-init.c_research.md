# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-qualifier-const-init.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-qualifier-const-init.c`
Purpose: checks constant initializers for `__ptrauth`-qualified data and function pointers, including arrays and structs with address-discriminated and non-discriminated slots. Important symbols are `external_int`, `external_function`, globals `g1`..`g4`, `ga`, `gs1`, `gs2`, `f1`, `f2`, `fa`, `fs1`, `fs2`; dependency is ptrauth constant syntax in global initializers. Integration role: ensures Clang can materialize correct `ptrauth(...)` constants for static storage; risk is slot-address calculation accuracy.
