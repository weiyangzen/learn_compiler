# Research: sources/linux/include/crypto/internal/acompress.h

## Purpose
This internal header defines registration, request context, fallback, stream-pool, and walking helpers for asynchronous compression algorithms in the kernel crypto API.

## Important APIs and Data Structures
`struct acomp_alg` extends the public acomp callbacks with algorithm metadata. `struct crypto_acomp_stream` and `struct crypto_acomp_streams` manage per-CPU or pooled compression streams protected by locks. `struct acomp_walk` abstracts walking source and destination data as scatterlists, vmalloc-backed buffers, or virtual buffers. `ACOMP_FBREQ_ON_STACK()` and `acomp_fbreq_on_stack_init()` support fallback requests.

## Control Flow
Providers register with `crypto_register_acomp()` or batch registration helpers. Callers allocate requests, and drivers use the inline context helpers to access transform and request private storage. Walk helpers advance through source and destination data and report consumed bytes. Fallback paths create a nested request on the stack and submit it to the fallback transform.

## Dependencies
The header depends on public acomp definitions, `crypto/algapi.h`, scatterwalk helpers, CPU masks, spinlocks, and workqueue type declarations.

## Integration Points
Compression drivers use this header to expose acomp algorithms and to share stream resources. Template or wrapper algorithms can use fallback helpers and `crypto_acomp_fb()` to delegate to a child implementation.

## Risks
The stream pool must be locked and released consistently, especially in bottom-half contexts. Walkers must respect whether the request is scatterlist, virtual, or non-DMA backed. Fallback requests on the stack depend on fixed request-size assumptions and must not outlive the caller.

## Test and Build Signals
Build signals are crypto compression providers compiling against this internal API. Runtime signals include successful compression and decompression for scatterlist and virtual requests, correct fallback behavior, stream allocation/free without leaks, and lockdep-clean use of `crypto_acomp_lock_stream_bh()`.
