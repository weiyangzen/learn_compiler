# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_tls_get_addr.h

## Purpose
Declares the sanitizer DTLS bookkeeping structures and APIs used to model per-thread dynamic TLS discovered through `__tls_get_addr`.

## Important APIs/Data Structures
- `struct DTLS`: top-level per-thread DTLS registry.
- `struct DTLS::DTV { uptr beg, size; }`: records one TLS block’s base and size.
- `struct DTLS::DTVBlock`: fixed-size page-friendly node containing many `DTV` entries and an atomic `next` link.
- `template <typename Fn> void ForEachDVT(DTLS*, const Fn&)`: iterates all recorded DTV slots.
- API declarations: `DTLS_on_tls_get_addr`, `DTLS_Get`, `DTLS_Destroy`, `DTLSInDestruction`.

## Control Flow
The header is structural rather than executable. Callers obtain the current thread’s `DTLS`, populate slots through `DTLS_on_tls_get_addr`, iterate with `ForEachDVT`, and must invoke `DTLS_Destroy` during thread teardown before the TLS object disappears.

## Dependencies
Depends on sanitizer atomics and common internal type definitions. The design assumes `DTVBlock` remains within 4096 bytes and enforces that with `static_assert`.

## Integration Points
Included by sanitizer runtimes that intercept TLS resolution or scan TLS ranges. `ForEachDVT` provides a generic traversal hook for code that needs to inspect every recorded block without exposing allocation details.

## Risks
The public comment history documents glibc-version-specific heuristics and deprecates older allocation-detection tricks, so downstream users must not assume the API is portable beyond the supported sanitizer/glibc interception path. `ForEachDVT` trusts that the caller is not racing with destruction.

## Test/Build Signals
Header-only shape checks come from the `static_assert` on block size. Consumers should be covered by TLS interception and thread teardown tests; if not linked on a platform with interception disabled, the corresponding `.cpp` emits stubbed behavior.
