# Research: sources/gcc/libsanitizer/tsan/tsan_platform_posix.cpp

## Purpose
This file implements the common POSIX shadow/meta-shadow reservation logic and the memory-layout compatibility checker. It is the central place where TSan reserves its virtual address ranges and protects the gaps between application regions.

## Important APIs/data structures
- `DontDumpShadow` applies `MADV_DONTDUMP` to shadow regions when enabled.
- `InitializeShadowMemory` maps the main shadow and meta-shadow ranges with `MmapFixedSuperNoReserve`, invokes `InitializeShadowMemoryPlatform`, and resolves optional user callbacks `__tsan_on_initialize` and `__tsan_on_finalize`.
- `TryProtectRange` and `ProtectRange` establish inaccessible guard regions with `MmapFixedNoAccess`.
- `CheckAndProtect` walks current process mappings with `MemoryMappingLayout`, validates that everything live is either app memory, heap, VDSO, or a guard page, and optionally protects the unused holes between valid regions.

## Control flow
During runtime initialization, `InitializeShadowMemory` first maps shadow, then meta shadow, then invokes platform-specific post-processing such as Linux `.rodata` tagging. `CheckAndProtect` is used earlier and later by platform code: first for compatibility probing, then for final guard-page installation. When protection is enabled, it seals the gaps between app ranges, shadow, meta shadow, heap, and high memory, with a special layout path for iOS and extra upper-address protection for s390x.

## Dependencies
The file depends on sanitizer common mapping and dynamic linker helpers from `sanitizer_common`, `sanitizer_errno.h`, `sanitizer_procmaps.h`, and `dlfcn.h`. It also consumes the region accessors from `tsan_platform.h` and runtime/global flags from `tsan_rtl.h`.

## Integration points
`tsan_rtl.cpp` calls `InitializeShadowMemory` during `Initialize`. `tsan_platform_linux.cpp` and `tsan_platform_mac.cpp` call `CheckAndProtect` during platform bring-up to decide whether to proceed, re-exec, or abort. The `on_initialize` and `on_finalize` function pointers it resolves are stored and dispatched by `tsan_rtl.cpp`.

## Risks
Failure here is process-fatal because every later access assumes the reserved regions exist and are isolated. The compatibility check is conservative; unexpected mappings from loaders, kernels, sandboxes, or allocator side effects can cause startup failure even if the process might have otherwise run. The logic also assumes app/heap/VDSO segmentation matches the mapping tables in `tsan_platform.h`.

## Test/build signals
The file is enabled only for `SANITIZER_POSIX` and emits explicit fatal messages for failed shadow mappings and failed protection ranges. The guidance about `-fPIE`/`-pie` is an important runtime/build signal: position-independent executables are part of the supported deployment model. The optional `MADV_DONTDUMP` path is also externally observable through `TSAN_OPTIONS=use_madv_dontdump=0`.
