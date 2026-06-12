# Research: sources/linux/crypto/deflate.c

## Purpose
`deflate.c` provides the kernel crypto API’s asynchronous compression (`acomp`) implementation for Deflate, primarily for IPCOMP-style use.

## Important APIs and Data Structures
`struct deflate_stream` wraps a `z_stream_s` plus flexible-array workspace storage.

`deflate_streams` is a `struct crypto_acomp_streams` descriptor used to allocate and recycle per-CPU/per-context compression state through `crypto_acomp_alloc_streams()`.

Top-level operations are `deflate_compress()` and `deflate_decompress()`, with the bulk of SG walking done in `deflate_compress_one()` and `deflate_decompress_one()`.

## Control Flow
Initialization (`deflate_init()`) lazily allocates the shared stream pool under `deflate_stream_lock`.

Compression locks one stream context with `crypto_acomp_lock_stream_bh()`, initializes zlib for raw deflate output via `zlib_deflateInit2()`, then iterates over source and destination segments using `acomp_walk_virt()`. The inner loop repeatedly obtains destination space, feeds source bytes, selects `Z_NO_FLUSH` or `Z_FINISH`, and updates the walk state until `Z_STREAM_END`.

Decompression is similar: `zlib_inflateInit2()` sets raw-deflate mode, the walk feeds source segments, and nested loops advance both source and destination SGs until `Z_STREAM_END`. If no output space is available and inflate cannot consume input, the file returns `-ENOSPC`.

Module init registers a single `acomp_alg` named `deflate`; module exit unregisters it and frees the stream pool.

## Dependencies
The file depends on the in-kernel zlib implementation, `acomp_walk_*` SG helpers, per-CPU stream management from `internal/acompress`, and dynamic allocation helpers such as `kvmalloc_flex()`.

## Integration Points
This algorithm is exposed as `deflate` / `deflate-generic` to the crypto API. Any in-kernel subsystem using `crypto_acomp` can request it.

The stream-pool design avoids repeated workspace allocation on each request and matches the crypto async-compression abstraction rather than exposing raw zlib state to callers.

## Risks
Correctness depends on careful source/destination walk bookkeeping. `req->dlen` is updated only on successful stream termination; partial progress is not surfaced as success.

The code treats unexpected zlib return codes as `-EINVAL`, so diagnosing malformed compressed input or internal state mismatch depends on callers and debug logs rather than richer errno mapping.

Output sizing is caller-sensitive. Too-small destination buffers produce `-ENOSPC`, especially in decompression where expansion can exceed compressed input length significantly.

## Test/Build Signals
The module registers through `crypto_register_acomp(&acomp)` and advertises `deflate` aliases.

Build/runtime signals include successful stream-pool allocation, correct raw-deflate zlib initialization, and round-trip compression/decompression of SG-backed buffers without `-ENOSPC` or `-EINVAL`.
