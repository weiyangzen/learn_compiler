# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_tls_get_addr.cpp

## Purpose
`sanitizer_tls_get_addr.cpp` implements runtime tracking for glibc dynamic TLS blocks discovered through intercepted `__tls_get_addr` calls. It lets sanitizers learn per-thread linker-allocated TLS ranges that otherwise have no stable public enumeration API.

## Important APIs/Data Structures
`DTLS_on_tls_get_addr()`, `DTLS_Get()`, `DTLS_Destroy()`, `DTLSInDestruction()`, and the weak `__sanitizer_get_dtls_size()` interface are the visible behaviors. Internally it uses `TlsGetAddrParam`, thread-local `DTLS dtls`, `DTLS::DTVBlock`, `DTLS::DTV`, `number_of_live_dtls`, `kDestroyedThread`, and architecture-specific `kDtvOffset`.

## Control Flow
When TLS interception is enabled, `DTLS_on_tls_get_addr()` decodes the DSO id and offset, allocates or finds a DTV entry, computes the TLS block start from the returned address, filters known static TLS, asks allocator metadata for a dynamic TLS size, and records each block only once. `DTLS_Destroy()` atomically marks the per-thread chain as destroyed and unmaps every DTV block.

## Dependencies
The file depends on sanitizer atomics, allocator interface weak hooks, common mapping helpers, common flags, platform interceptor feature macros, and glibc TLS layout assumptions. It is compiled into sanitizer_common only when `SANITIZER_INTERCEPT_TLS_GET_ADDR` is supported.

## Integration Points
Sanitizer runtimes call this from the `__tls_get_addr` interceptor and thread teardown paths so tools can unpoison, scan, or ignore TLS storage accurately. The weak allocated-size hooks integrate with allocator implementations without requiring a hard dependency on a specific sanitizer allocator.

## Risks
The logic is glibc-specific and relies on DTV offset constants for selected architectures. Failed size detection records `{tls_beg, 0}`, which avoids repeated work but can hide dynamic TLS from later handling. Atomic block publication must avoid races with thread destruction, and misuse after `kDestroyedThread` would corrupt teardown state.

## Test/Build Signals
Build signals are platform-gated compilation and successful linkage of weak sanitizer interfaces. Runtime signals include verbose `__tls_get_addr` tracing, bounded `number_of_live_dtls`, no leaks from `DTLS_Destroy()`, correct static TLS filtering, and sanitizer tests that exercise TLS allocation on Linux targets.
