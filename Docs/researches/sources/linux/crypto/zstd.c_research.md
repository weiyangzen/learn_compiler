# Research: sources/linux/crypto/zstd.c

## Purpose
This file exposes Zstandard compression and decompression through the Linux Crypto API asynchronous compression (`acomp`) interface.

## Important APIs/data structures
- `struct zstd_ctx`: per-stream workspace plus cached compression/decompression context pointers and chosen parameters.
- `zstd_alloc_stream()` / `zstd_free_stream()`: allocate shared stream contexts for the acomp stream pool.
- `zstd_compress()` / `zstd_decompress()`: scatterwalk-based streaming operations.
- `zstd_compress_one()` / `zstd_decompress_one()`: fast paths for fully contiguous requests.
- `static struct crypto_acomp_streams zstd_streams` and `static struct acomp_alg zstd_acomp`.

## Control flow
Module init registers the acomp algorithm; first use calls `zstd_init()`, which allocates a stream pool under `zstd_stream_lock`. Each compress/decompress request locks a stream context with `crypto_acomp_lock_stream_bh()`, initializes either a cstream or dstream over the preallocated workspace, and then drives source/destination scatterwalk segments. If the request is fully contiguous in one source and one destination segment, the code takes a simpler one-shot fast path. Otherwise compression alternates between consuming source slices and flushing/end-streaming output, while decompression repeatedly feeds source slices into `zstd_decompress_stream()` until exhausted. On any failure, `req->dlen` is zeroed before unlocking the stream.

## Dependencies
- Kernel Zstandard library from `<linux/zstd.h>`.
- Crypto acomp interfaces from `<crypto/internal/acompress.h>`.
- Scatterwalk/acomp walking helpers.
- `kvmalloc_flex()` / `kvfree()` for large workspace allocation.

## Integration points
- Registered as `"zstd"` / `"zstd-generic"` in the Crypto API acomp namespace.
- Uses `crypto_acomp_alloc_streams()` so multiple requests can share a bounded pool of reusable workspaces.
- Serves consumers that want compression behind Crypto API-style request objects rather than direct libzstd calls.

## Risks
- Maximum supported window/input size is capped by `ZSTD_MAX_WINDOWLOG` and `ZSTD_MAX_SIZE`, which may reject larger workloads silently at the API boundary.
- The streaming code is more failure-prone than the one-shot path because it must coordinate multiple source/destination fragments and flush/end semantics.
- Global stream-pool management means lifetime bugs around module unload or concurrent init/fini would be serious, though the lock and explicit free path reduce that risk.

## Test/build signals
- Explicit fast paths exist for contiguous full-buffer requests, suggesting an intended optimization and an easy behavioral branch to test.
- Returns `-ENOSPC` when destination walking produces no writable space.
- Module exit unregisters the algorithm and then frees the global stream pool with `crypto_acomp_free_streams()`.
