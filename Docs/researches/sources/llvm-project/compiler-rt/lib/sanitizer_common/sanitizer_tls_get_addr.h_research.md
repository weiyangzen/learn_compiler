# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_tls_get_addr.h

## Purpose
`sanitizer_tls_get_addr.h` declares the dynamic TLS tracking contract used by sanitizer runtimes around glibc `__tls_get_addr` interception.

## Important APIs/Data Structures
The central data structure is `DTLS`, containing chained `DTVBlock` pages with `DTV {beg, size}` entries and an atomic `dtv_block` head. The public API declares `ForEachDVT()`, `DTLS_on_tls_get_addr()`, `DTLS_on_libc_memalign()`, `DTLS_Get()`, `DTLS_Destroy()`, and `DTLSInDestruction()`.

## Control Flow
Callers obtain the current thread's `DTLS` via `DTLS_Get()`, let the interceptor populate DTV entries through `DTLS_on_tls_get_addr()`, optionally iterate recorded entries with `ForEachDVT()`, and call `DTLS_Destroy()` before thread storage is reclaimed.

## Dependencies
The header depends on sanitizer atomics, common integer types, and glibc-specific dynamic TLS behavior described in the file comments. It deliberately avoids standard C++ library dependencies.

## Integration Points
This header is included by the TLS interceptor implementation and sanitizer code that needs to scan or suppress per-thread TLS blocks. It bridges low-level interception with higher-level leak and memory checking logic.

## Risks
`ForEachDVT()` assumes the caller handles lifetime and destruction races. The DTV block layout is tuned to fit one page, so changes to atomics or pointer sizes can affect capacity. The declared `DTLS_on_libc_memalign()` is part of the wider TLS allocation tracking story even though this file's implementation is elsewhere.

## Test/Build Signals
Compile-time signals include the `static_assert` on `DTVBlock` size and successful inclusion by TLS-aware sanitizer code. Runtime signals are each dynamic TLS block being reported once, clean teardown before thread destruction, and no iteration over destroyed DTLS chains.
