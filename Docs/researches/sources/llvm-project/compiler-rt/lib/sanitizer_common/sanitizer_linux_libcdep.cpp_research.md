# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_linux_libcdep.cpp

## Purpose
`sanitizer_linux_libcdep.cpp` implements platform services that intentionally depend on libc, pthread, dynamic loader, or syslog facilities. It covers signal action dispatch, stack/TLS discovery, module enumeration, RSS/CPU queries, Android/syslog reporting, monotonic time, re-exec, and dynamic shadow mapping.

## Important APIs/Data Structures
- `internal_sigaction` prefers FreeBSD's direct syscall or a weak `real_sigaction` before falling back to libc `sigaction`.
- `GetThreadStackTopAndBottom`, `GetThreadStackAndTls`, `GetTlsSize`, `ThreadDescriptorSize`, and `ThreadSelf` expose stack/TLS ranges for sanitizers and leak scanning.
- `TlsBlock` records static TLS block bounds, alignment, and module id from `dl_iterate_phdr`.
- `CollectStaticTlsBlocks`, `GetStaticTlsBoundary`, and architecture-specific `GetTls` branches derive current-thread TLS ranges.
- `ListOfModules::init` uses `dl_iterate_phdr` and `LoadedModule` to record PT_LOAD ranges and GNU build IDs.
- `GetRSS`, `GetNumberOfCPUs`, `AndroidLogInit`, `WriteOneLineToSyslog`, `LogMessageOnPrintf`, `MonotonicNanoTime`, `ReExec`, `MapDynamicShadow`, and `MapDynamicShadowAndAliases` provide process-wide runtime services.

## Control Flow
Initialization starts with libc/version discovery when available. `InitTlsSize` computes `thread_descriptor_size`, optionally using glibc private symbols and `_dl_get_tls_static_info`; fallback tables cover older glibc and several architectures. TLS discovery either uses direct thread-pointer arithmetic, Android's `__libc_get_static_tls_bounds`, NetBSD TCB fields, or dynamic-loader enumeration. Stack discovery uses `/proc` maps during early main-thread initialization and `pthread_getattr_np` or Solaris thread APIs later.

Module listing iterates program headers, special-cases the first module as the executable path, adds PT_LOAD ranges, and extracts `NT_GNU_BUILD_ID` notes. Dynamic shadow mapping reserves a larger inaccessible range, aligns the usable region, and unmaps padding. Alias mapping uses Linux `mremap` to create repeated aliases for HWASan-style layouts.

## Dependencies
This file depends on pthread, libc, dynamic loader APIs (`dlsym`, `dl_iterate_phdr`, `dl_phdr_info`), ELF program headers, `/proc/self/statm`, `syslog`, `sched_getaffinity`, and platform sysctl/auxv mechanisms. It also relies heavily on `sanitizer_linux.h`, `sanitizer_procmaps.h`, `sanitizer_flags.h`, and internal mmap/vector/string utilities.

## Integration Points
LeakSanitizer and ThreadSanitizer consume stack/TLS ranges and thread descriptor sizing. Symbolization and reporting consume `ListOfModules` and build IDs. Runtime initialization calls `InitializePlatformEarly`, `InitTlsSize`, and `InitializePlatformCommonFlags`. Shadow-memory setup uses `MapDynamicShadow` and `MapDynamicShadowAndAliases`; ASLR handling calls `ReExec`.

## Risks
TLS layout code is highly version- and architecture-sensitive. glibc private symbols, static linking, musl behavior, FreeBSD `dlpi_tls_data`, and Android API levels all change which path is valid. Calling `__tls_get_addr` can force allocation and may be unsafe in some early contexts. The module-note parser must avoid reading malformed PT_NOTE memory, which it partially guards. Shadow aliasing relies on Linux-only `mremap` behavior.

## Test/Build Signals
Signals include compiler-rt sanitizer builds on glibc, musl, Android, FreeBSD, NetBSD, Solaris, and multiple architectures. Runtime tests should validate stack/TLS bounds, leak scanning through TLS and pthread-specific keys, module UUID/build-id enumeration, RSS fallback behavior when `/proc` is blocked, Android logging, monotonic time during preinit, re-exec path selection, and dynamic shadow alignment/aliasing.
