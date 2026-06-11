# Research: sources/llvm-project/clang/lib/Headers/__clang_spirv_libdevice_declares.h

Source group: `group-004922-04012e84cbe1`
Grouped report: `Docs/researches/groups/group-004922-04012e84cbe1_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_spirv_libdevice_declares.h`
- Purpose: declarations-only layer for SPIR-V/OpenCL-style libdevice math and integer helper entry points.
- Important symbols: `_CLC_OVERLOAD` and `_CLC_CONSTFN` annotate a broad overload set of `__spirv_ocl_*` functions plus predicates like `__spirv_IsNan`, `__spirv_IsInf`, and `__spirv_IsFinite`.
- Dependencies/integration: uses C++ `extern "C"` or temporarily redefines `bool` in C mode; this is the symbol contract consumed by `__clang_spirv_math.h`.
- Risks/study notes: ABI depends on overloadability and exact scalar signatures; several operations expected in higher-level wrappers are absent here and therefore must be synthesized there; pointer-taking functions like `frexp`, `modf`, `remquo`, and `sincos` need exact calling convention/address-space compatibility.
