# Research: sources/llvm-project/clang/test/Sema/ext_vector_components.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/ext_vector_components.c`
Swizzle/component-access test for ext vectors. `float2/3/4/16`, `vec4_0`, and helpers `lo/hi/ev/od` cover `.xyzw`, `.rgba`, `.s01`, duplicate-component assignment bans, nested swizzles, and shorthand aliases. Integration role is parsing and semantic resolution of vector component syntax; study note: duplicate write masks are the main lvalue-specific hazard.
