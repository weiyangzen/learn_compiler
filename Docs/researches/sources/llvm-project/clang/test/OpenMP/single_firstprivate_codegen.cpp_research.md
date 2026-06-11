# Research: sources/llvm-project/clang/test/OpenMP/single_firstprivate_codegen.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/single_firstprivate_codegen.cpp`
Codegen regression for `single firstprivate`, with PCH, lambda, blocks, and `-fopenmp-simd` variants. Important symbols are `St`, templated `S<T>`, globals `g/test/t_var/vec/s_arr/var`, and the extensive `CHECK1/CHECK3/CHECK4` IR asserting firstprivate copies, array element construction/destruction, `__kmpc_single`, `__kmpc_end_single`, and implicit barrier emission. Dependencies are Clang OpenMP lowering, C++ copy-ctor/destructor semantics, blocks/lambda capture lowering, and `FileCheck`; integration role is proving that firstprivate cloning for scalars, arrays, and non-trivial objects survives serialization and alternate front-end modes. Risks are subtle lifetime bugs, incorrect outlined-function capture ABI, or barrier behavior regressions; study the generated temporary `St` objects and array copy loops.
