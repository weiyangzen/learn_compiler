# Research: sources/llvm-project/clang/test/OpenMP/parallel_if_codegen_PR51349.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_if_codegen_PR51349.cpp`
Purpose: targeted regression for PR51349 around attributes/inlining of outlined functions from `#pragma omp parallel if(0)` versus unconditional parallel. Important symbols are `foo`, `_Z3foov.omp_outlined`, and `_Z3foov.omp_outlined.1`; the test distinguishes serialized lowering for `if(0)` and validates function attrs under default and `-fno-inline`. Integration role: protects optimizer/codegen contracts, especially `alwaysinline` vs `noinline` on generated helpers; risk is sensitivity to attribute policy changes.
