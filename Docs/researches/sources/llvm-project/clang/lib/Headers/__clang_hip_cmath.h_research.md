# Research: sources/llvm-project/clang/lib/Headers/__clang_hip_cmath.h

Source group: `group-004921-3d395e0388f0`
Grouped report: `Docs/researches/groups/group-004921-3d395e0388f0_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_hip_cmath.h`
- Purpose: HIP/OpenMP AMDGCN analogue of the CUDA cmath overlay, defining device-friendly math overloads and `std` imports for HIP compilation.
- Key configuration: `__DEVICE__`/`__CONSTEXPR__` differ between HIP and `__OPENMP_AMDGCN__`; host headers are skipped under `__HIPCC_RTC__`; OpenMP mode uses variant regions to work around system headers with non-conforming `isinf/isnan` return types.
- Important implementation pieces: direct wrappers for core functions (`abs`, `fma`, `frexp`, comparisons, classification, `pow(int)`); `_Float16` support via `__builtin_fmaf16` and `__ocml_pown_f16`; large macro-generated float overload set via `__DEF_FUN*`.
- C++ overload resolution: custom traits (`__hip_enable_if`, `__hip::is_integral`, `is_arithmetic`, `__promote`) drive template overloads so integer/mixed arithmetic calls resolve to the correct floating implementation without ambiguity.
- Namespace integration: for non-RTC, re-exports many functions into the active `std` namespace, with a guarded exception for `isinf`/`isnan` under libstdc++ due to known global-vs-std signature differences.
- Platform-specific additions: MSVC-only `<ymath.h>` compatibility defines `_Cosh`, `_Sinh`, `_Dtest`, `_FDtest`, etc., as device-callable overloadables.
- Risks/study notes: overload complexity is high and split across HIP, RTC, OpenMP, libc++, libstdc++, and MSVC cases; comments explicitly note unsupported `nexttoward` and partial `_Float16` trait coverage.
