# Research: sources/llvm-project/clang/test/OpenMP/irbuilder_safelen_order_concurrent.cpp

Source group: `group-005876-986792a5282f`
Grouped report: `Docs/researches/groups/group-005876-986792a5282f_research.md`

## `sources/llvm-project/clang/test/OpenMP/irbuilder_safelen_order_concurrent.cpp`

- **Purpose:** Same basic coverage as `irbuilder_safelen.cpp`, but for OpenMP 5.0 with `#pragma omp simd safelen(3) order(concurrent)`, verifying that `order(concurrent)` changes emitted loop metadata/access semantics.
- **Important symbols/configuration:** `simple`; `RUN` uses `-fopenmp-version=50`; first loop metadata `[[LOOP3]]` includes `llvm.loop.parallel_accesses`, `llvm.loop.vectorize.enable`, and `llvm.loop.vectorize.width = 3`; access group `[[ACC_GRP2]]` is attached throughout the first loop body.
- **Dependencies:** Same core dependencies as the previous file: FileCheck, IRBuilder OpenMP SIMD lowering, LLVM loop/access-group metadata, and captured-statement helpers.
- **Integration role:** Narrow regression test for the OpenMP 5.0 semantic difference introduced by `order(concurrent)`. It ensures the first SIMD loop is treated as parallel-access-safe in IR, unlike the 4.5 `safelen`-only case.
- **Risks:** Also compile-only and uses uninitialized local state in the loop body. The test is particularly brittle around metadata composition/order, since it asserts exact loop metadata nodes and access-group attachment.
- **Study notes:** The useful comparison is against `irbuilder_safelen.cpp`: both use `safelen(3)`, but only this file expects `!llvm.access.group` on the first loop body and `llvm.loop.parallel_accesses` on that loop’s metadata because of `order(concurrent)`.
