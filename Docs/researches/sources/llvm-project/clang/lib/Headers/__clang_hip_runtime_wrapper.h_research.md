# Research: sources/llvm-project/clang/lib/Headers/__clang_hip_runtime_wrapper.h

Source group: `group-004922-04012e84cbe1`
Grouped report: `Docs/researches/groups/group-004922-04012e84cbe1_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_hip_runtime_wrapper.h`
- Purpose: compiler-injected umbrella wrapper that sets up HIP language attributes, device runtime allocation, and pulls in HIP device math/stdlib/cmath support.
- Important symbols/config: defines `__host__`, `__device__`, `__global__`, `__shared__`, `__constant__`, `__managed__`, cluster attributes, weak device `__cxa_pure_virtual`/`__cxa_deleted_virtual`, device `malloc`/`free`, and `__CLANG_HIP_RUNTIME_WRAPPER_INCLUDED__`.
- Dependencies/integration: gated by `__HIP__`; version-dependent behavior from `HIP_VERSION_MAJOR/MINOR`; pre-4.05 path uses `__HIP_ENABLE_DEVICE_MALLOC__`, newer path uses `__ockl_dm_alloc`/`__ockl_dm_dealloc`, with ASan-specialized allocators when enabled; includes `__clang_hip_libdevice_declares.h`, `__clang_hip_math.h`, `__clang_hip_stdlib.h`, and cmath/complex support.
- Risks/study notes: device allocation semantics change across HIP versions and sanitizer modes; the `nullptr` fallback macro includes a trailing semicolon, which is unusual and could be macro-fragile; RTC mode recreates basic libc macros/types locally, so namespace leakage is controlled via push/pop macros.
