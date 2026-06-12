# Research: sources/linux/crypto/lz4.c

## Purpose
Wraps the kernel LZ4 library as a synchronous compression (`scomp`) algorithm named `lz4`. It allocates the LZ4 scratch workspace, calls the library compression and decompression routines, and exposes them through the Crypto API compression registration path.

## Important APIs/data structures
The implementation is intentionally small: `lz4_alloc_ctx()` and `lz4_free_ctx()` manage the per-stream workspace, `__lz4_compress_crypto()` and `__lz4_decompress_crypto()` adapt the raw LZ4 APIs, and the `struct scomp_alg scomp` descriptor ties those callbacks to the crypto type layer.

## Control flow
Module init registers the `scomp` descriptor. Each compression request receives a caller-provided buffer and destination length pointer, runs `LZ4_compress_default()`, and returns `-EINVAL` if the library reports no output. Decompression calls `LZ4_decompress_safe()`, rejects negative returns, and updates the destination length on success. Module exit unregisters the algorithm.

## Dependencies
Depends on `<linux/lz4.h>` for the codec implementation and `<crypto/internal/scompress.h>` for the compression type interface. Context memory is obtained with `vmalloc()` because the LZ4 scratch area is large enough that physically contiguous allocation is undesirable.

## Integration points
This file plugs LZ4 into the generic `scomp` and async-compression bridge provided elsewhere in `crypto/scompress.c`. Any Crypto API consumer that requests the `lz4` compression transform ends up invoking these callbacks with workspace management handled by the `scomp` core.

## Risks
The wrapper is thin, so almost all behavioral risk comes from buffer sizing and library semantics. Callers must provide adequate destination space, and zero-length compressed output is treated as an error. Because the file keeps no extra metadata, interoperability relies on users already knowing the framing and maximum expansion rules of raw LZ4 streams.

## Test/build signals
Successful module registration and linkability against the in-kernel LZ4 library are the main build signals. Runtime validation is simple: compressing valid input should produce nonzero output, decompression should restore the original payload, and failures should map to `-EINVAL` rather than corrupting lengths.
