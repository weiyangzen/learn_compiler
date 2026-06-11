# Research: sources/llvm-project/clang/test/Sema/ext_vector_conversions.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/ext_vector_conversions.c`
Smaller vector-conversion test emphasizing scalar-to-vector splats and no bitcast-style reinterpretation. `char4`, `short4`, `float1`, and `test` show float-to-char-vector rejection and long-long-to-short-vector precision warnings. Integration role is conversion policy separation between ext vectors and old-style vector types.
