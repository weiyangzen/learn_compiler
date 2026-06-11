# Research: sources/llvm-project/clang/test/OpenMP/irbuilder_safelen.cpp

Source group: `group-005876-986792a5282f`
Grouped report: `Docs/researches/groups/group-005876-986792a5282f_research.md`

## `sources/llvm-project/clang/test/OpenMP/irbuilder_safelen.cpp`

- **Purpose:** Checks IRBuilder lowering for `#pragma omp simd safelen(3)` under OpenMP 4.5, especially loop metadata and induction-variable remapping for a non-unit stride loop.
- **Important symbols/configuration:** `simple`; `RUN` uses `-fopenmp-version=45`; first loop is `simd safelen(3)`, second is plain `simd`; metadata `[[LOOP2]]` carries `llvm.loop.vectorize.enable = true` and `llvm.loop.vectorize.width = 3`; second loop gets `[[ACC_GRP5]]` and `llvm.loop.parallel_accesses`.
- **Dependencies:** FileCheck, Clang IRBuilder OpenMP lowering, LLVM loop metadata, and the synthesized helpers `__captured_stmt` through `__captured_stmt.3`.
- **Integration role:** Focused regression for how `safelen` becomes vector-width metadata and how `simd` loops are lowered without the OpenMP runtime. It also checks that source stride `5` is preserved through the logical-to-physical IV mapping helpers.
- **Risks:** Compile-only test; the source body dereferences uninitialized `p`, so it is not executable correctness coverage. The test is sensitive to metadata policy: if IRBuilder changes whether `safelen` also implies parallel-access groups, this file will fail.
- **Study notes:** The first loop’s body has no `!llvm.access.group`; only vectorization metadata is asserted. The second plain `simd` loop does carry a parallel-access group. That contrast is the key semantic point in this file.
