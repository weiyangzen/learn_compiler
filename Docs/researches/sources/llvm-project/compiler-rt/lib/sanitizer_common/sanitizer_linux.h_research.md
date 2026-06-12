# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_linux.h

## Purpose
`sanitizer_linux.h` declares the shared Linux/POSIX-family platform interface used by sanitizer runtimes. It exposes syscall wrappers, signal-mask helpers, `/proc` thread enumeration, TLS/thread descriptor probes, ELF region walking, memory release semantics, and Android TLS accessors.

## Important APIs/Data Structures
- `ProcSelfMapsBuff` and `MemoryMappingLayoutData` store cached `/proc/self/maps` state for memory map iteration.
- `ReadProcMaps` loads process maps for non-Haiku targets.
- `internal_getdents`, `internal_sigaltstack`, `internal_sigprocmask`, `internal_prctl`, `internal_arch_prctl`, `internal_sigaction_norestorer`, `internal_clone`, and `internal_uname` declare low-level OS entry points.
- `ScopedBlockSignals` is an RAII guard that restores the previous signal mask.
- `ThreadLister` returns `Error`, `Incomplete`, or `Ok` while listing thread IDs from `/proc/<pid>/task`.
- `ThreadDescriptorSize` and `ThreadSelf` expose thread/TLS metadata for leak scanning and platform internals.
- `LibraryNameIs`, `ForEachMappedRegion`, and `ReleaseMemoryPagesToOSAndZeroFill` are shared helpers for module matching and memory reclamation.
- Android-only `__get_tls` and `get_android_tls_ptr` provide access to Bionic's sanitizer TLS slot.

## Control Flow
The header is enabled for FreeBSD, Linux, NetBSD, Solaris, and Haiku. It declares common wrappers first, then narrows declarations by OS: Linux gets `prctl`, x86_64 `arch_prctl`, norestorer signal action, clone variants, and uname; FreeBSD gets `procctl`; NetBSD gets a smaller clone signature. Android architecture branches implement inline TLS pointer reads through assembly and expose slot 6 as the sanitizer TLS slot.

## Dependencies
The header depends on `sanitizer_common.h`, internal definitions, POSIX abstractions, and platform-limit headers for FreeBSD, NetBSD, POSIX, and Solaris. It forward-declares `link_map`, `utsname`, and `linux_dirent` to avoid including more system headers in users of the interface.

## Integration Points
Most sanitizer platform code includes this header to call interceptor-safe OS wrappers before libc is fully initialized. Stop-the-world, leak scanning, stack discovery, module enumeration, signal installation, and Android thread state all rely on these declarations. `ReleaseMemoryPagesToOSAndZeroFill` defines a Linux-specific stronger guarantee used by allocators and shadow-memory code.

## Risks
The header's compile-time platform matrix is dense. Adding a new architecture requires matching declarations here and definitions in `sanitizer_linux.cpp` or an architecture-specific file. Android TLS inline assembly is sensitive to ABI changes. `ReleaseMemoryPagesToOSAndZeroFill` asserts Linux semantics and must not be generalized to non-Linux targets without checking zero-fill guarantees.

## Test/Build Signals
Build coverage should include all guarded OS families and Android architectures with `__get_tls`. Tests that exercise thread listing, signal masking, internal clone users, TLS slot storage, and memory release zero-fill provide the strongest runtime signals.
