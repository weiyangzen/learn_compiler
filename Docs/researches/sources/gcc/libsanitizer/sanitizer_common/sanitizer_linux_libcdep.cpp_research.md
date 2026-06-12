# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_linux_libcdep.cpp

## Purpose
This file implements the libc-dependent half of the sanitizer Unix platform layer. Where `sanitizer_linux.cpp` focuses on raw syscalls and early bootstrap, this file handles facilities that necessarily touch libc, the dynamic loader, pthread metadata, TLS layout discovery, module enumeration, syslog integration, monotonic timing, re-exec logic, and dynamic shadow alias mapping.

## Important APIs/data structures
- `internal_sigaction`: libc-facing signal-action wrapper with FreeBSD special handling.
- Stack/TLS discovery: `GetThreadStackTopAndBottom`, `InitTlsSize`, `ThreadDescriptorSize`, `ThreadSelf`, `GetTls`, `GetTlsSize`, `GetThreadStackAndTls`.
- TLS helpers and data:
  - `thread_descriptor_size`, `g_tls_size`, `g_use_dlpi_tls_data`,
  - `TlsBlock`, `CollectStaticTlsBlocks`, `GetStaticTlsBoundary`,
  - `TlsPreTcbSize()` for several architectures.
- Module enumeration: `AddModuleSegments`, `dl_iterate_phdr_cb`, `ListOfModules::init`.
- Process/resource helpers: `GetRSS`, `GetNumberOfCPUs`, `MonotonicNanoTime`, `ReExec`, `UnmapFromTo`.
- Shadow-memory mapping: `MapDynamicShadow`, `MapDynamicShadowAndAliases`, `CreateAliases`, `MmapSharedNoReserve`, `MremapCreateAlias`.
- Logging hooks: `AndroidLogInit`, `WriteOneLineToSyslog`, `SetAbortMessage`, `LogMessageOnPrintf`.

## Control flow
- Signal installation first chooses the safest implementation path:
  - FreeBSD uses the syscall entry point directly to avoid libc interposition-table initialization hazards.
  - Other targets use `real_sigaction` if present, otherwise plain `sigaction`.
- Main-thread stack discovery at initialization uses `/proc` mappings plus `RLIMIT_STACK`; non-main threads use `pthread_getattr_np` or Solaris thread APIs.
- TLS sizing is a layered detection pipeline:
  - infer glibc version,
  - optionally read `_thread_db_sizeof_pthread`,
  - optionally query `_dl_get_tls_static_info`,
  - otherwise fall back to architecture/version-specific hard-coded pthread sizes.
- Runtime TLS address discovery is also layered:
  - Android can call `__libc_get_static_tls_bounds`,
  - some glibc targets use O(1) thread-pointer arithmetic,
  - others walk loader `dl_phdr_info` records to infer static TLS boundaries,
  - NetBSD reads the TCB and the main module TLS block explicitly.
- `GetThreadStackAndTls` computes both stack and TLS ranges, then clips stack/TLS overlap for non-main threads so later scanners do not double-count.
- Module enumeration uses `dl_iterate_phdr`, emits loaded PT_LOAD segments, and captures build IDs from PT_NOTE records when present.
- RSS and CPU count query procfs, sysctl, affinity, or OS-specific fallbacks depending on platform and sandbox conditions.
- `ReExec` reconstructs the executable path from auxv, sysctl, `getexecname`, or `/proc/self/exe`, then calls `internal_execve` with current argv/env.
- Dynamic shadow mapping allocates a larger no-access reservation, aligns the chosen shadow subrange, unmaps margins, and optionally creates alias mappings via shared anonymous memory plus `mremap`.

## Dependencies
- Internal sanitizer components: allocator internals, atomics, file I/O, flags, glibc-version helpers, procmaps, Solaris helpers.
- System libraries and loader APIs: `dlsym`, `dl_iterate_phdr`, pthreads, syslog, auxv, TLS ABIs, `clock_gettime`, `getrusage`, `sched_getaffinity`.
- Target-specific TLS ABIs such as `__tls_get_addr`, `__tls_get_offset`, and NetBSD TCB accessors.

## Integration points
- LeakSanitizer and stack/TLS scanners depend on `GetThreadStackAndTls`, `GetTlsSize`, `ThreadDescriptorSize`, and `ThreadSelf`.
- Common runtime initialization calls `InitTlsSize`, `MonotonicNanoTime`, Android logging setup, and `InitializePlatformCommonFlags`.
- Shadow-memory backends consume `MapDynamicShadow` and `MapDynamicShadowAndAliases`.
- Symbolization and diagnostics depend on `ListOfModules::init`, `GetRSS`, `GetNumberOfCPUs`, `WriteOneLineToSyslog`, and `SetAbortMessage`.

## Risks
- Many TLS calculations are ABI- and libc-version-sensitive. The fallback tables are practical but brittle if pthread layout changes.
- Shadow alias creation depends on Linux `mremap` semantics and will fail outside that contract.
- `ReExec` assumes the reconstructed executable path is valid in the current namespace and loader context.
- Procfs and affinity-based queries may fail in sandboxed environments, leading to fallback behavior that is intentionally approximate.
- The file mixes early-init constraints, loader interactions, and allocator-sensitive code, so seemingly harmless libc calls can cause startup regressions.

## Test/build signals
- Strong compile-time branching by libc, OS, and architecture is the primary build signal.
- The file includes many comments tied to known glibc/Bionic/FreeBSD bugs and version transitions; maintaining those cases is part of regression coverage.
- Assertions (`CHECK`, `RAW_CHECK`) around TLS boundaries, syscalls, and re-exec failures indicate that sanitizer startup treats these paths as hard requirements.
- Runtime confidence comes from successful leak scanning, module listing, shadow mapping, and crash logging on each supported ABI rather than from unit tests in this file.
