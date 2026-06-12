# Research: sources/linux/fs/jffs2/compr_lzo.c

## Purpose
Provides the LZO compressor backend for JFFS2 using the kernel LZO implementation.

## Important APIs/data structures
- `jffs2_lzo_compress()` compresses one input buffer into the caller-provided output buffer.
- `jffs2_lzo_decompress()` safely decompresses LZO data and verifies the output length.
- `jffs2_lzo_comp` registers priority, name, compression id, callbacks, and enabled state.
- Global `lzo_mem` and `lzo_compress_buf` are shared workspaces guarded by `deflate_mutex`.

## Control flow
Initialization allocates a compression workspace and a worst-case PAGE_SIZE output buffer, then registers the compressor. Compression locks the shared workspace, calls `lzo1x_1_compress()`, rejects output larger than the destination limit, copies compressed bytes to the caller buffer, and updates `*dstlen`. Decompression calls `lzo1x_decompress_safe()` and requires the decompressed length to match the requested destination length. Exit unregisters the backend and frees workspaces.

## Dependencies
- Uses `<linux/lzo.h>` for `lzo1x_1_compress()`, `lzo1x_decompress_safe()`, `LZO1X_MEM_COMPRESS`, and sizing helpers.
- Uses `vmalloc()`/`vfree()` for workspaces and a mutex for serialization.
- Depends on `compr.h` for registration and compressor metadata.

## Integration points
- Registered through `jffs2_lzo_init()` when `CONFIG_JFFS2_LZO` is enabled.
- Selected by priority, favour-LZO, force-LZO, or mount override modes in `compr.c`.
- The GC dnode rewrite path may recompress data with LZO through the generic compressor interface.

## Risks
- Compression is serialized globally because the LZO workspace is global; this is simple but limits concurrency.
- The workspace output buffer is sized for PAGE_SIZE worst-case compression, so callers that pass larger source lengths depend on upper layers constraining write chunks.
- Returning `-1` for both size overflow and backend failure gives the selector no detailed reason.

## Test/build signals
- Requires `CONFIG_JFFS2_LZO` and kernel LZO support to compile the real backend.
- Mount/write/read tests with force-LZO are the clearest functional signal.
- Decompression length mismatch returns failure and should appear as JFFS2 decompressor warnings from the dispatcher.
