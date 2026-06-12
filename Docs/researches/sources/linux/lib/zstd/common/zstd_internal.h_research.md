# Research: sources/linux/lib/zstd/common/zstd_internal.h

## Purpose
`zstd_internal.h` is the central private common header for zstd compression and decompression. It defines shared format constants, sequence coding tables, block metadata types, copy helpers, workspace policy constants, and cross-module private declarations that must remain identical across zstd subsystems.

## Important APIs/Data Structures
- Shared constants include frame and block header sizes, frame checksum size, minimum match length, literal and sequence symbol limits, and FSE log sizes for LL, ML, and offset tables.
- Default normalized distributions and bit-width arrays are provided for literal length (`LL_*`), match length (`ML_*`), and offset (`OF_*`) entropy tables.
- `blockType_e` identifies raw, RLE, compressed, and reserved block types.
- `SymbolEncodingType_e` identifies basic, RLE, compressed, and repeat entropy table encodings.
- `ZSTD_frameSizeInfo` carries block count, compressed size, and decompressed bound.
- `blockProperties_t` carries decoded block type, last-block flag, and original size.
- `ZSTD_overlap_e`, `ZSTD_copy8()`, `ZSTD_copy16()`, `ZSTD_wildcopy()`, and `ZSTD_limitCopy()` implement shared copy primitives.
- `ZSTD_cpuSupportsBmi2()` wraps CPU feature probing for dynamic BMI2 dispatch.

## Control Flow
Most content is constants and inline helpers. Copy flow uses architecture-specific vector intrinsics when available, then falls back to zstd memory wrappers. `ZSTD_wildcopy()` chooses a short-offset overlap path or a faster non-overlap/vector-width path and intentionally may over-read or over-write within documented bounds.

The header also declares private functions such as `ZSTD_getcBlockSize()`, `ZSTD_decodeSeqHeaders()`, and `ZSTD_invalidateRepCodes()` for implementation files that need common parsing or context operations.

## Dependencies
- Internal headers: `compiler.h`, `cpu.h`, `mem.h`, `debug.h`, `error_private.h`, `fse.h`, and `huf.h`.
- Public kernel headers: `<linux/zstd.h>` for public types and strategies, and `<linux/xxhash.h>` for checksum interfaces.
- FSE and HUF static-linking APIs are enabled before including their headers.

## Integration Points
- Compression code uses the default entropy tables, sequence constants, copy helpers, and BMI2 detection.
- Decompression code uses block type definitions, block property decoding contracts, and shared entropy limits.
- `zstd_common.c` includes this header for public version/error wrapper context.
- Frame parsing and sequence header decoding depend on the format constants defined here.

## Risks
- Constants here encode zstd format semantics; changes can break compressed data compatibility.
- `ZSTD_wildcopy()` permits controlled over-read/write, so callers must reserve `WILDCOPY_OVERLENGTH` slack correctly.
- Default normalized tables must remain synchronized with encoder/decoder sequence handling.
- The public-private boundary is broad; including extra implementation details here can increase rebuild and coupling costs.

## Test/Build Signals
- Full zstd compression/decompression builds validate shared declarations.
- Round trips using default entropy tables validate `LL_defaultNorm`, `ML_defaultNorm`, and `OF_defaultNorm`.
- Boundary tests for block headers, frame sizes, and overlapping match copies validate the copy and format constants.
