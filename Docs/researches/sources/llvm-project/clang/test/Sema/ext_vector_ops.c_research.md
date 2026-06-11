# Research: sources/llvm-project/clang/test/Sema/ext_vector_ops.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/ext_vector_ops.c`
Operator matrix for integer/float/ext-vector interactions. Typedefs `v2u`, `v2s`, `v2f` and functions `test1`, `test_int_vector_scalar`, `test_float_vector_scalar`, `test_enum_vector_scalar`, `test_incomplete_enum` check which arithmetic, logical, bitwise, shift, assignment, and enum cases are allowed or rejected. Integration role is the semantic contract for vector/scalar operator overloading in C extensions.
