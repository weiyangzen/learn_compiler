# Research: sources/linux/fs/jffs2/compr_rtime.c

## Purpose
Implements JFFS2's simple RTIME byte-oriented LZ77-like compressor and decompressor.

## Important APIs/data structures
- `jffs2_rtime_compress()` encodes literal bytes plus repeat lengths based on last positions for each byte value.
- `jffs2_rtime_decompress()` rebuilds the output using the same last-position table.
- `positions[256]` tracks the most recent output/source position per byte.
- `jffs2_rtime_comp` registers the backend as `JFFS2_COMPR_RTIME`.

## Control flow
Compression initializes all byte positions to zero, then emits each input byte followed by a run length capped at 255. If the output grows at least as large as the consumed input, the backend fails so the selector can try another backend or store uncompressed data. Decompression reads byte/run pairs until `destlen` bytes are produced, copying repeated bytes either byte-by-byte for overlap or by `memcpy()` for non-overlap.

## Dependencies
- Uses Linux kernel types, errno, string helpers, and JFFS2 compression ids.
- Depends on `compr.h` for the compressor registration contract.

## Integration points
- Registered by `jffs2_rtime_init()` when `CONFIG_JFFS2_RTIME` is enabled.
- Participates in priority and size-based compressor selection.
- Handles on-flash nodes marked with `JFFS2_COMPR_RTIME` during read or GC.

## Risks
- The decompressor trusts encoded input enough to read byte/run pairs until output is full; corrupt input is mostly detected only by overrun checks and upper-layer CRCs.
- Compression only succeeds if emitted pairs are smaller than consumed input, so many inputs fall back to other compressors.
- The disabled state depends on the optional `JFFS2_RTIME_DISABLED` macro.

## Test/build signals
- Compile with `CONFIG_JFFS2_RTIME`.
- Functional signals are successful round-trip writes and reads with rtime selected by priority/size mode.
- Corruption tests should rely on raw node CRC checks plus decompressor overrun rejection.
