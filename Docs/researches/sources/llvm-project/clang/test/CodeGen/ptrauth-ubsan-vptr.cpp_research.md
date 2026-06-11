# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-ubsan-vptr.cpp

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-ubsan-vptr.cpp`
Purpose: regression ensuring UBSan vptr checks on arm64e/AArch64 do not introduce unnecessary ptrauth auth/strip operations around virtual dispatch or `dynamic_cast`. Important symbols are polymorphic classes `S`, `T`, and functions `foo1`, `foo2`; dependencies are `-fsanitize=vptr` and virtual-call lowering. Integration role: guards sanitizer integration with authenticated C++ ABI objects; risk is subtle because both UBSan and ptrauth manipulate vptr-related code paths.
