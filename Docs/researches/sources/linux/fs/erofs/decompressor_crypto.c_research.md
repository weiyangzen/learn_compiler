# Research: sources/linux/fs/erofs/decompressor_crypto.c

## Purpose
This file adds optional hardware or crypto-API accelerated decompression support for EROFS compressed data, currently with a configured DEFLATE engine example.

## Important APIs/Data Structures
Public functions are `z_erofs_crypto_decompress`, `z_erofs_crypto_enable_engine`, `z_erofs_crypto_disable_all_engines`, and `z_erofs_crypto_show_engines`. It uses `struct z_erofs_crypto_engine`, `struct crypto_acomp`, scatterlists, `struct acomp_req`, and a global RW semaphore.

## Control Flow
`z_erofs_crypto_decompress` looks up an enabled engine for the request algorithm under a read lock, allocates missing output pages, and calls `__z_erofs_crypto_decompress`. The inner function fixes compressed input size, allocates an async compression request, builds source and destination scatterlists from page arrays, submits `crypto_acomp_decompress`, waits for completion, maps failures to `-EIO`, and releases resources. Engine enable walks known engine names, allocates a crypto transform if not already present, and stores it under a write lock; disable frees all transforms.

## Dependencies
The file depends on the Linux crypto asynchronous compression API, scatterlist helpers, EROFS decompression request contracts, page allocation helpers, and config-gated inclusion through `CONFIG_EROFS_FS_ZIP_ACCEL`.

## Integration Points
The DEFLATE decompressor attempts crypto acceleration for full decoding and falls back to software on `-EOPNOTSUPP`. Engine enable/show/disable are exposed through EROFS control paths outside this listed subset.

## Risks
Engine lookup and transform lifetime require correct locking because decompression can run concurrently with enable/disable operations. Scatterlist construction must match adjusted page offsets and sizes. Partial decoding is not accelerated by the current DEFLATE caller.

## Test/Build Signals
Tests should build with and without zip acceleration, enable a supported engine name, verify engine reporting, exercise successful accelerated decompression, fallback when no engine is available, and cleanup through disable-all.
