# Research: sources/llvm-project/clang/test/OpenMP/nvptx_lambda_pointer_capturing.cpp

Source group: `group-005883-da2082a7ce32`
Grouped report: `Docs/researches/groups/group-005883-da2082a7ce32_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_lambda_pointer_capturing.cpp`
- Purpose: host-codegen test for lambda captures that include pointers, ensuring offload mapping uses the lambda object plus pointee-related entries rather than redundant reloads.
- Important symbols/configuration: templates `omp_loop`, `omp_loop_ref`, `C<FTy>::xoo`, `zoo`, and main’s `[=]` lambdas over `p` and `q`. FileCheck focuses on size/type tables (`[[SIZES_*]]`, `[[TYPES_*]]`), GEPs into the anonymous lambda type, and storage into `baseptrs`/`ptrs`.
- Dependencies/integration: host-only offload launch path through `__tgt_target_kernel`; no NVPTX device IR is checked here. PCH reuse is also validated.
- Risks/study notes: the test is deliberately about mapping metadata shape, so pointer-size differences (`CHECK-32` vs `CHECK-64`) matter. The `CHECK-NOT` sequences show an efficiency/correctness concern: avoid extra loads of lambda pointers before mapping.
