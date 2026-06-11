# Research: sources/llvm-project/clang/test/Sema/arm-cde-immediates.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-cde-immediates.c`
Large immediate-validation suite for Arm CDE/CDEFP/MVE builtins. It checks coprocessor-role gating (`GCP` vs `CDE`), constant-integer requirements, precise valid ranges for `__arm_cx*`, `__arm_vcx*`, and vector variants, plus “multiple of” style constraints. Study note: this file effectively documents the frontend contract for Arm CDE builtin encodings.
