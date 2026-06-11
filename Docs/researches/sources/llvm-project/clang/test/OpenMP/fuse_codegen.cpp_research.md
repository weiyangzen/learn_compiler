# Research: sources/llvm-project/clang/test/OpenMP/fuse_codegen.cpp

Source group: `group-005873-fee7c089cb14`
Grouped report: `Docs/researches/groups/group-005873-fee7c089cb14_research.md`

## `sources/llvm-project/clang/test/OpenMP/fuse_codegen.cpp`
Purpose: LLVM IR regression for OpenMP 6.0 `fuse` lowering, including nested fuse and `looprange`.

Important symbols/configuration: `foo1`..`foo5` cover two-loop fusion, templated loop bounds/steps, reverse-style loops, nested fused regions, range-for loops over arrays, and `looprange(2,2)` partial fusion. FileCheck asserts the generated scalar control-flow pattern: trip-count capture, max-trip selection (`DOTOMP_FUSE_MAX`), unified fused index, per-loop guarded execution, and preservation of `llvm.loop.mustprogress` metadata. Both direct compile and PCH replay are checked.

Dependencies/integration role: tests frontend lowering for `fuse` before any later optimization, including canonicalization of disparate loop forms into a shared index space.

Risks/study notes: very IR-shape dependent. The checks expose Clang’s current fusion strategy: compute each loop’s logical trip count, iterate to the maximum, and guard each original body independently.
