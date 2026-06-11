# Research: sources/llvm-project/clang/test/Sema/aarch64-sme-attrs-openmp-captured-region.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme-attrs-openmp-captured-region.c`
Purpose: tests incompatibility between SME streaming/ZA/ZT0 function attributes and OpenMP constructs that create captured regions.

Important symbols/configuration: functions annotated with `__arm_streaming`, `__arm_locally_streaming`, `__arm_inout("za")`, `__arm_new("za")`, `__arm_inout("zt0")`, and `__arm_new("zt0")` all use `#pragma omp parallel for` and expect diagnostics. Separate “okay” cases use `#pragma omp unroll full`, which does not create a captured region.

Dependencies/integration: depends on `-fopenmp` plus `+sme` and `+sme2`. Dual C/C++ RUN lines verify both diagnostic spellings.

Risks/study notes: this is a policy test for semantic restrictions, not codegen. The distinction between OpenMP directives that do and do not synthesize captured regions is the main study point.
