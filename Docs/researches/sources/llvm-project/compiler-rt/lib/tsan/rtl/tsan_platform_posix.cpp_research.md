# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_platform_posix.cpp

## Purpose
This file implements POSIX shadow-memory setup and process mapping validation for non-Go TSan. It reserves and protects the runtime's shadow and meta-shadow regions and checks that existing mappings do not conflict with TSan's platform address layout.

## Important APIs/Data Structures
`InitializeShadowMemory` maps `[ShadowBeg(), ShadowEnd())` and `[MetaShadowBeg(), MetaShadowEnd())` with `MmapFixedSuperNoReserve`, marks them non-dumpable through `DontDumpShadow`, runs platform-specific shadow setup, and resolves optional `__tsan_on_initialize` and `__tsan_on_finalize` hooks with `dlsym`. `CheckAndProtect` scans `MemoryMappingLayout`, detects incompatible mappings, and optionally protects gaps between app, shadow, meta, heap, and high app memory.

## Control Flow
Initialization maps the shadow first, applies `MADV_DONTDUMP` when enabled, maps meta shadow, applies the same dump policy, and calls `InitializeShadowMemoryPlatform`. Layout checking iterates `/proc`-style mappings, ignores known heap/app/guard/vdso regions, optionally warns on unexpected mappings, and returns false on conflict. If protection is requested, it maps no-access guard ranges between all TSan regions.

## Dependencies
The file depends on sanitizer POSIX common APIs, errno handling, process maps, `dlfcn.h`, TSan platform mappings, and runtime hook globals declared in `tsan_rtl.h`.

## Integration Points
Platform-specific startup calls `CheckAndProtect` before and after allocator setup. Main runtime initialization calls `InitializeShadowMemory`. Linux/mac platform files provide `InitializeShadowMemoryPlatform`; Linux uses it to map rodata shadow markers.

## Risks
Failure to reserve exact ranges is fatal and often indicates missing PIE linkage or incompatible ASLR. `DontDumpShadow` treats failed `MADV_DONTDUMP` as fatal unless disabled, which can affect constrained environments. `ignore_heap` must match whether allocator heap mappings already exist.

## Test/Build Signals
Signals include successful startup with `-fPIE -pie`, fatal output for incompatible mappings, coverage for `use_madv_dontdump=0`, and tests that shadow/meta guard ranges block unexpected mappings.
