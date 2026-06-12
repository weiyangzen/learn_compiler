# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_linux.h

## Purpose
This header declares the Linux/FreeBSD/NetBSD/Solaris/Haiku-facing API surface used by sanitizer runtimes for low-level OS services. It is the contract between generic sanitizer code and the platform implementations in `sanitizer_linux.cpp`, `sanitizer_linux_libcdep.cpp`, and platform-specific companion files.

## Important APIs/data structures
- `ProcSelfMapsBuff` and `MemoryMappingLayoutData`: support `/proc/self/maps` parsing on non-Haiku targets.
- `linux_dirent`: forward declaration for raw directory entry parsing through `internal_getdents`.
- Signal helpers: `internal_sigaltstack`, `internal_sigprocmask`, `SetSigProcMask`, `BlockSignals`, and RAII wrapper `ScopedBlockSignals`.
- Linux/OS-specific calls: `internal_prctl`, `internal_arch_prctl`, `internal_sigaction_norestorer`, `internal_clone`, `internal_uname`, `internal_procctl`.
- `ThreadLister`: lightweight thread enumerator using `/proc/<pid>/task`.
- TLS and loader helpers: `ThreadDescriptorSize`, `ThreadSelf`, `LibraryNameIs`, `ForEachMappedRegion`.
- `ReleaseMemoryPagesToOSAndZeroFill`: Linux-specific semantic wrapper over `ReleaseMemoryPagesToOS`.
- Android TLS helpers: `TLS_SLOT_SANITIZER`, `__get_tls` macros, `get_android_tls_ptr`.

## Control flow
- This file contains declarations only, but the intended flow is clear:
  - generic runtime code calls these helpers instead of libc,
  - platform `.cpp` files provide implementations chosen by preprocessor guards,
  - Android builds can retrieve a sanitizer-reserved TLS slot directly,
  - clients use `ThreadLister` as a stateful enumerator over raw `/proc` data.
- `ScopedBlockSignals` encodes an acquire/restore lifecycle that callers use around sensitive startup or thread-creation regions.

## Dependencies
- Internal headers: `sanitizer_common.h`, `sanitizer_internal_defs.h`, `sanitizer_platform_limits_*`, `sanitizer_posix.h`.
- System-facing opaque types: `link_map`, `utsname`, `__sanitizer_sigset_t`.
- Platform feature macros from `sanitizer_platform.h`.

## Integration points
- Generic sanitizer runtime code includes this header to access the low-level OS abstraction layer.
- `sanitizer_linux.cpp` and `sanitizer_netbsd.cpp` implement most declarations; `sanitizer_linux_libcdep.cpp` implements TLS/thread-descriptor related declarations.
- Android runtimes rely on `get_android_tls_ptr()` to access the reserved Bionic TLS slot for sanitizer thread data.
- LeakSanitizer, stop-the-world code, module enumeration, and signal handling all consume declarations from this header.

## Risks
- The API surface is conditionally compiled and easy to misuse if callers assume a declaration exists on every target.
- Duplicate declarations such as `internal_sigdelset` and multiple `internal_clone` signatures reflect platform branching and increase maintenance burden.
- Callers must understand which functions are raw-syscall-safe versus libc-dependent; the header does not encode that distinction.

## Test/build signals
- The header enforces platform gating at compile time; unsupported targets do not see these declarations.
- `ALWAYS_INLINE`, deleted copy operations, and inline Android assembly macros indicate the header participates directly in correctness-sensitive generated code.
- Build success across supported targets is a primary signal; runtime verification occurs in the implementing `.cpp` files.
