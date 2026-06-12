# Research: sources/linux/lib/zstd/decompress/zstd_decompress_block.h

## Purpose

`zstd_decompress_block.h` declares the internal block-decompression interface used by Zstd decompression code. It exposes the compressed-block decoder, FSE table builder, and deprecated block wrapper while keeping implementation details in `zstd_decompress_block.c`.

## Important APIs and Data Structures

- `streaming_operation` distinguishes `not_streaming` from `is_streaming`; the block decoder uses it when deciding where literals can be buffered.
- `ZSTD_decompressBlock_internal()` decompresses one compressed block into a caller-provided destination and returns the decoded size or a Zstd error code.
- `ZSTD_buildFSETable()` builds one sequence-symbol decoding table from normalized counts and base/additional-bit arrays.
- `ZSTD_decompressBlock_deprecated()` is the internal declaration used to wrap the public deprecated `ZSTD_decompressBlock()` without warnings.
- Included types include `ZSTD_DCtx`, `blockProperties_t`, and `ZSTD_seqSymbol`.

## Control Flow

This header does not implement runtime control flow. It defines the call boundary: frame or streaming decompression code parses block metadata, then calls `ZSTD_decompressBlock_internal()` with the correct streaming mode. FSE table setup paths call `ZSTD_buildFSETable()` after validating normalized counts.

## Dependencies

The header includes kernel Zstd public definitions from `<linux/zstd.h>`, shared Zstd constants and block metadata from `common/zstd_internal.h`, size definitions from `zstd_deps.h`, and internal decoder symbol definitions from `zstd_decompress_internal.h`.

## Integration Points

This file connects the internal frame decompressor, block decompressor implementation, and dictionary entropy-loading code. It is also included by the source aggregation path used for in-kernel decompression builds.

## Risks

The declared APIs require already-validated table parameters for `ZSTD_buildFSETable()`, so callers must preserve validation ordering. Passing the wrong streaming mode can cause literal buffering decisions to overwrite active history. The workspace alignment and size requirements are documented here and must match `ZSTD_BUILD_FSE_TABLE_WKSP_SIZE`.

## Test and Build Signals

Build signals are compile-time agreement between this header and `zstd_decompress_block.c`, especially for `ZSTD_DCtx`, `ZSTD_seqSymbol`, and workspace constants. Runtime signals come indirectly from block decompression tests that exercise non-streaming and streaming callers.
