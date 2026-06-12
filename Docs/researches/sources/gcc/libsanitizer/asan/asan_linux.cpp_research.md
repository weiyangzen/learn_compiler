# Research: sources/gcc/libsanitizer/asan/asan_linux.cpp

## Purpose
Holds Linux-family platform support for ASan, including dynamic shadow placement, runtime compatibility checks, limited context-stack handling, `dlsym(RTLD_NEXT)` access, and optional ASLR re-exec behavior. The same file also covers FreeBSD, NetBSD, Solaris, and Haiku variants behind preprocessor branches.

## Important APIs/data structures
- `FindDynamicShadowStart`, plus `FindPremappedShadowStart` when `ASAN_PREMAP_SHADOW` is enabled.
- `AsanCheckDynamicRTPrereqs`, `AsanCheckIncompatibleRT`, `TryReExecWithoutASLR`.
- `FlushUnneededASanShadowMemory`, `AsanDlSymNext`, `HandleDlopenInit`.
- `SignContextStack`, `ReadContextStack`, and `HashContextStack` for `swapcontext` support.
- `asan_rt_version_t` and exported `__asan_rt_version` used to detect static/dynamic runtime conflicts.

## Control flow
During startup, the runtime asks `FindDynamicShadowStart` for a valid shadow base; this either uses a pre-mapped Android/ARM shadow region or calls `MapDynamicShadow`. On Linux, `AsanCheckDynamicRTPrereqs` may abort if a dynamic ASan runtime is not first in the DSO list, and `AsanCheckIncompatibleRT` scans loaded mappings or shared state to reject mixed static/dynamic runtimes. If the virtual memory layout is incompatible, `TryReExecWithoutASLR` can disable ASLR via `personality()` and re-exec. For `swapcontext` interception, the file hashes `ucontext_t::uc_stack` metadata into `ss_flags` and later uses that signature to recover the context stack bounds for shadow clearing.

## Dependencies
- ASan interceptor, internal, premap-shadow, and thread headers.
- `sanitizer_common` flags, hashing, procmaps, libc, and platform helpers.
- Platform facilities such as `dl_iterate_phdr`, `personality`, `dlsym`, `ucontext`, and `sys/mman`.

## Integration points
- Called from runtime initialization to choose shadow mapping and validate runtime deployment.
- Supplies helper implementations referenced from `asan_internal.h` and consumed by `asan_interceptors.cpp`.
- Coordinates with `asan_premap_shadow.cpp` when shadow is reserved by ifunc.

## Risks
- `AsanApplyToGlobals` is explicitly `UNIMPLEMENTED()`, so image-global enumeration is absent on these targets in this file.
- Library-order checks and runtime-kind checks can terminate the process very early, which is correct but operationally brittle in unusual preload setups.
- The `swapcontext` signature scheme overloads `uc_stack.ss_flags`; if an external consumer depends on those flags, false negatives or incompatibilities are possible.

## Test/build signals
- Platform-guarded compilation across several Unix variants is a major build signal.
- Runtime error messages about incompatible runtimes or bad library order are explicit operational signals.
- `ASAN_PREMAP_SHADOW` branches imply Android/ARM-specific coverage expectations.
