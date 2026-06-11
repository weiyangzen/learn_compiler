# Research: sources/llvm-project/clang/test/OpenMP/target_device_codegen.cpp

Source group: `group-005921-146bd242c290`
Grouped report: `Docs/researches/groups/group-005921-146bd242c290_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_device_codegen.cpp`
- Purpose: host codegen regression for `device(...)` clause lowering on `target`, including plain `device(n)`, `device(device_num:n)`, and future-style `device(ancestor:n)` when reverse offload is enabled.
- Important configuration: standard runs plus `OMP99` mode with `-fopenmp-version=99` and `#pragma omp requires reverse_offload`; SIMD-only negative checks ensure no offload runtime use in SIMD mode.
- Important symbols/checks: `foo(int n)` is the only function. Normal device clauses store `n` into the kernel-argument device field and call `__tgt_target_kernel`; reverse-offload mode uses direct host fallback (`__omp_offloading...`) for `ancestor`, validated by `REV` checks that forbid `__tgt_target_kernel`.
- Dependencies: depends on target-launch ABI (`__tgt_target_kernel`) and on front-end/runtime agreement about reverse-offload semantics.
- Integration role: captures how the `device` clause alters the launch target and how ancestor mode bypasses normal offload launching.
- Risks/study notes: the interesting distinction is semantic rather than structural: `device_num` and bare `device` lower similarly, while `ancestor` switches execution strategy entirely once reverse offload is enabled.
