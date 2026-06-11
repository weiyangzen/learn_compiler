# Research: sources/llvm-project/clang/lib/Headers/__clang_hip_libdevice_declares.h

Source group: `group-004922-04012e84cbe1`
Grouped report: `Docs/researches/groups/group-004922-04012e84cbe1_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_hip_libdevice_declares.h`
- Purpose: declares the HIP/AMDGCN device-library surface that later wrapper headers call, mostly OCML math entry points plus a few OCKL and ASan helpers.
- Important symbols: `__PRIVATE_AS` for `opencl_private` pointers; large `__ocml_*` families for `f32`, `f64`, `_Float16`, and packed `__2f16`; `__ockl_fdot2`; device ASan hooks and `ASAN_POISON_MEMORY_REGION` / `ASAN_UNPOISON_MEMORY_REGION`.
- Dependencies/integration: optionally includes `hip/hip_version.h`; relies on `__device__`, `_Float16`, vector extension attributes, and Clang feature tests. This is a declarations-only ABI bridge consumed by HIP math/runtime wrappers.
- Risks/study notes: correctness depends on exact symbol names, pointer address spaces, and attributes (`const` vs `pure`) matching backend libraries; some declarations contain duplicated `__device__` attributes, which is harmless but worth noticing when auditing generated headers.
