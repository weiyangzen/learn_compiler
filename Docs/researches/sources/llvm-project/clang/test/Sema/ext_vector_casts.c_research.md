# Research: sources/llvm-project/clang/test/Sema/ext_vector_casts.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/ext_vector_casts.c`
Ext-vector conversion and operator diagnostic suite under `-flax-vector-conversions=none -Wconversion`. The many typedefs (`float2/3/4`, `int4`, `short8`, `stride4`, etc.) drive size-mismatch casts, scalar splats, precision/signedness warnings, and illegal conversions; `RDar15091442_get_stride4` and `Func` are regression-specific cases. Integration role is vector semantic checking plus warning quality for implicit splats/casts.
