# Research: sources/llvm-project/clang/lib/Headers/__clang_spirv_builtins.h

Source group: `group-004922-04012e84cbe1`
Grouped report: `Docs/researches/groups/group-004922-04012e84cbe1_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_spirv_builtins.h`
- Purpose: declares SPIR-V builtin-variable accessors and generic-to-address-space pointer cast helpers for SPIR-V/SYCL-style device code.
- Important symbols/config: address-space macros (`__global`, `__local`, `__private`, `__constant`, `__generic`), `__SPIRV_BUILTIN_ALIAS`, builtin queries like `__spirv_BuiltInGlobalInvocationId`, and overload sets for `__spirv_GenericCastToPtrExplicit_*` and inline `__spirv_GenericCastToPtr_*`.
- Dependencies/integration: relies on `__has_builtin(__builtin_spirv_*)` to decide whether aliasing to Clang builtins is available; `__SYCL_DEVICE_ONLY__` changes `__generic` handling.
- Risks/study notes: this file is ABI-shaping because address spaces are encoded in types; if builtin aliasing is unavailable, declarations remain but lose direct builtin mapping; the inline non-explicit cast helpers are simple C-style casts, so backend legality depends on target rules outside this file.
