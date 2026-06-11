# Research: sources/llvm-project/clang/test/OpenMP/nvptx_lambda_capturing.cpp

Source group: `group-005883-da2082a7ce32`
Grouped report: `Docs/researches/groups/group-005883-da2082a7ce32_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_lambda_capturing.cpp`
- Purpose: verifies host and NVPTX lowering for lambdas captured into `target` and `target parallel` regions, including member lambdas, reference captures, and templated forwarding of callables.
- Important symbols/configuration: template `foo(const T&)`, struct `S::foo()`, main-scope lambda `L`, and extensive FileCheck for `__tgt_target_kernel`, `__kmpc_target_init`, `__kmpc_parallel_60`, captured baseptr/ptr arrays, lambda object copies, and outlined kernels. CHECK1/2/3 cover host IR, device IR, and PCH-reloaded device IR.
- Dependencies/integration: integrates host offload launching and device runtime execution; lambda closures are materialized, copied, and sometimes patched on device (`this` pointer rebinding in `S::foo()` device code).
- Risks/study notes: this is one of the more ABI-sensitive tests because it checks closure layout, map entries, and exact capture rewriting. Strong reference for how OpenMP maps C++ lambda objects and nested target/parallel constructs across host/device boundaries.
