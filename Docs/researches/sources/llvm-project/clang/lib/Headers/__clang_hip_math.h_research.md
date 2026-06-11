# Research: sources/llvm-project/clang/lib/Headers/__clang_hip_math.h

Source group: `group-004922-04012e84cbe1`
Grouped report: `Docs/researches/groups/group-004922-04012e84cbe1_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_hip_math.h`
- Purpose: implements device-side HIP/OpenMP AMDGCN math wrappers, mapping standard C/CUDA-like APIs and HIP intrinsics to OCML functions or AMDGCN builtins.
- Important symbols/config: `__DEVICE__`, `__FAST_OR_SLOW`, `__RETURN_TYPE`, and `__CLANG_GPU_DISABLE_MATH_WRAPPERS`; helper parsers `__make_mantissa_*` support `nan`/`nanf`; wrapper families cover float, double, rounded intrinsics, `min`/`max`, and host overloads gated by `__HIP_DEFINE_EXTENDED_HOST_MIN_MAX__` / `__HIP_DEFINE_MIXED_HOST_MIN_MAX__`.
- Dependencies/integration: depends on libdevice declarations from `__clang_hip_libdevice_declares.h`, AMDGCN builtins such as `__builtin_amdgcn_exp2f`, `__builtin_amdgcn_ldexpf`, and OpenMP thread-memory allocation pragmas for address-space-correct temporaries.
- Risks/study notes: several functions are explicit placeholders (`norm*`, `jn*`, `yn*`) using simple recurrences or scalar loops instead of library support; precision behavior changes materially under `__CLANG_GPU_APPROX_TRANSCENDENTALS__`; mixed host `min/max` overloads are intentionally off by default because signed/unsigned comparisons can silently change semantics.
