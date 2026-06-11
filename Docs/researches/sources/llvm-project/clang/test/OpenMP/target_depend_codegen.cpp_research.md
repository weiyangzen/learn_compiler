# Research: sources/llvm-project/clang/test/OpenMP/target_depend_codegen.cpp

Source group: `group-005921-146bd242c290`
Grouped report: `Docs/researches/groups/group-005921-146bd242c290_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_depend_codegen.cpp`
- Purpose: codegen test for `#pragma omp target` with `depend`, `nowait`, `if`, `device`, and custom mapper interactions, covering both host-side task construction and target-side outlined kernels.
- Important configuration: dual-mode testing for host IR (`CHECK`) and target-device IR (`TCHECK`) using prebuilt host bitcode via `-fopenmp-host-ir-file-path`; 32-bit/64-bit runs; SIMD-only negative checks.
- Important symbols/checks: template `TT`, `#pragma omp declare mapper(id: TT<long long, char> s) map(s.X, s.Y)`, and `foo(int n)` with three target regions. Host checks exercise `__kmpc_omp_task_alloc`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskwait_deps_51`, `__tgt_target_kernel`, and fallback outlined handlers `[[HVT0]]`/`[[HVT1]]`/`[[HVT2]]`.
- Dependencies: combines Clang OpenMP lowering, OpenMP runtime task ABI (`kmp_depend_info`, task records), target kernel ABI, and mapper plumbing. Static locals, VLAs, arrays, and mapper arrays all feed the generated task-private payload layout.
- Integration role: this is a cross-layer regression test between Sema, host task generation, mapper-aware marshalling, and device outlining.
- Risks/study notes: the `if (a)` split is the key complexity: one branch materializes full map arrays and mapper pointers, the other emits a smaller task payload. This file is also highly ABI-sensitive because task record layouts differ between 32-bit and 64-bit targets.
