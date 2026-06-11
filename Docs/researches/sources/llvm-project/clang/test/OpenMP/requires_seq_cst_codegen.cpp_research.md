# Research: sources/llvm-project/clang/test/OpenMP/requires_seq_cst_codegen.cpp

Source group: `group-005909-fd2c2f8280d0`
Grouped report: `Docs/researches/groups/group-005909-fd2c2f8280d0_research.md`

## `sources/llvm-project/clang/test/OpenMP/requires_seq_cst_codegen.cpp`
- Purpose: codegen test for `#pragma omp requires atomic_default_mem_order(seq_cst)`.
- Important configuration: direct compile, PCH round-trip, and SIMD-only negative runtime check.
- Important symbols: `foo()` with the same set of OpenMP atomic forms used in the other default-order files.
- Dependencies: OpenMP atomic lowering and LLVM sequentially consistent atomic IR generation.
- Integration role: establishes the strongest-order baseline: all operations become `seq_cst`.
- Risks covered: weakening of seq_cst defaults, inconsistent capture lowering, or PCH serialization drift.
- Study notes: together with the `acq_rel` and `relaxed` files, this gives a three-point matrix for the same AST under different TU-wide defaults.
