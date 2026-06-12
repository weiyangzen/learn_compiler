# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_tls_get_addr.cpp

## Purpose
Implements sanitizer-side tracking for `__tls_get_addr` so runtimes can identify dynamic TLS blocks, distinguish static TLS from dynamically allocated TLS, and expose DTLS ranges to tools that need to poison or inspect thread-local storage precisely.

## Important APIs/Data Structures
- `struct TlsGetAddrParam { uptr dso_id; uptr offset; }`: ABI view of the glibc argument passed to `__tls_get_addr`.
- `static __thread DTLS dtls`: per-thread DTLS registry stored in initial-exec TLS.
- `DTLS::DTVBlock` and `DTLS::DTV`: block-chained table of per-DSO TLS regions.
- `DTLS_on_tls_get_addr(...)`: main entry used by interceptors after a TLS lookup.
- `DTLS_Destroy()`, `DTLS_Get()`, `DTLSInDestruction(...)`: lifecycle and suspension helpers.
- Weak hooks `__sanitizer_get_allocated_size`, `__sanitizer_get_allocated_begin`, and exported weak definition `__sanitizer_get_dtls_size(...)`: allocator-assisted TLS size discovery.

## Control Flow
On supported platforms, `DTLS_on_tls_get_addr` parses the `dso_id` and `offset`, locates or lazily allocates the matching `DTV` slot through `DTLS_Find`, and exits early if the slot was already initialized. It computes `tls_beg` from the returned TLS address and architecture-specific `kDtvOffset`, then classifies the block as static TLS, allocator-known dynamic TLS, or unknown TLS. Static TLS and unknown cases are recorded with `size = 0`; allocator-recognized dynamic TLS stores both base and size and returns the `DTV` so the caller can act on the range. `DTLS_Destroy` atomically marks the thread’s DTLS list as destroyed and unmaps every `DTVBlock`.

## Dependencies
Depends on sanitizer allocator introspection (`sanitizer_allocator_interface.h`), atomics, common reporting/checking utilities, runtime flags (`common_flags()->intercept_tls_get_addr`), and platform interception gating via `SANITIZER_INTERCEPT_TLS_GET_ADDR`.

## Integration Points
Consumed by sanitizer interceptors around `__tls_get_addr` and by thread teardown code that must call `DTLS_Destroy` before thread exit. The weak `__sanitizer_get_dtls_size` contract lets allocator implementations improve DTLS detection without coupling this file to a specific allocator backend.

## Risks
The implementation relies on glibc-specific layout assumptions, architecture-specific DTV offsets, and allocator visibility into TLS allocations; mismatches can degrade detection to `{beg, 0}` and lose dynamic TLS size information. The lock-free lazy block creation and destruction markers must stay consistent with thread suspension and teardown, or tools may inspect freed DTLS state.

## Test/Build Signals
Build is conditional on `SANITIZER_INTERCEPT_TLS_GET_ADDR`; unsupported targets compile only no-op stubs. Logging via `VReport` and strict `CHECK` assertions indicate this code is expected to be exercised in sanitizer integration tests covering TLS interception, DTLS sizing, teardown, and architecture-specific offset handling.
