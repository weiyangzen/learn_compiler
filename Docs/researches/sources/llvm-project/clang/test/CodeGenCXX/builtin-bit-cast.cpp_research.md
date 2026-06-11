# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-bit-cast.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-bit-cast.cpp`
General CodeGen coverage for `__builtin_bit_cast` between scalars, structs, arrays, and complex types, both lvalue and rvalue. Important symbols are `two_ints`, `two_floats`, and functions like `test_aggregate_to_scalar`, `test_scalar_to_aggregate`, and `test_complex`; checks show either direct typed loads or `llvm.memcpy` into stack temporaries depending on representation. This integrates frontend semantic constraints with ABI-preserving IR generation; study note is that aggregates often return as coerced scalars/vectors in IR rather than literal struct returns.
