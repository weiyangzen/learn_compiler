# Research: sources/linux/lib/zstd/common/fse.h

## Purpose
`fse.h` is the shared public and static-linking interface for Finite State Entropy in the in-kernel zstd copy. It defines the compression/decompression API, table sizing macros, workspace sizing formulas, FSE state structures, and the inline encoder/decoder primitives used by `fse_compress.c`, `fse_decompress.c`, and Huffman table-header compression.

## Important APIs/Data Structures
- Public APIs include `FSE_compressBound()`, `FSE_isError()`, `FSE_getErrorName()`, `FSE_optimalTableLog()`, `FSE_normalizeCount()`, `FSE_writeNCount()`, `FSE_readNCount()`, `FSE_buildCTable()`, and `FSE_compress_usingCTable()`.
- Static-linking APIs include `FSE_buildCTable_wksp()`, `FSE_buildDTable_wksp()`, `FSE_decompress_wksp_bmi2()`, and `FSE_buildCTable_rle()`.
- `FSE_CTable` and `FSE_DTable` are opaque `unsigned` table element types with allocation driven by `FSE_CTABLE_SIZE*()` and `FSE_DTABLE_SIZE*()`.
- `FSE_CState_t` tracks compression state: current state value, state table, symbol transform table, and state log.
- `FSE_DState_t` tracks decompression state and points at a decode table of `FSE_decode_t` entries.
- `FSE_DTableHeader`, `FSE_decode_t`, and `FSE_symbolCompressionTransform` describe the memory layout consumed by inline state transitions.
- `FSE_repeat` records whether a previous table can be reused by higher-level sequence compression logic.

## Control Flow
The header documents the full FSE pipeline: histogram counts are normalized, serialized with `FSE_writeNCount()`, converted into a compression table, and then consumed by `FSE_compress_usingCTable()`. Decompression reverses that: `FSE_readNCount()` reconstructs normalized counts, a DTable is built, and `FSE_decompress_usingDTable()` style logic decodes symbols from the bitstream.

Inline compression starts with `FSE_initCState()` or `FSE_initCState2()`, emits symbols with `FSE_encodeSymbol()`, and flushes terminal states with `FSE_flushCState()`. Inline decompression starts by reading initial state bits with `FSE_initDState()`, repeatedly calls `FSE_decodeSymbol()` or the faster unsafe variant, and validates completion with `FSE_endOfDState()`.

## Dependencies
- `zstd_deps.h` supplies `size_t` and basic dependency wrappers.
- Static-linking mode includes `bitstream.h`; the inline functions also depend on integer types and endian helpers from `mem.h` through included headers.
- The implementation contracts depend on `FSE_MAX_TABLELOG`, `FSE_MIN_TABLELOG`, `FSE_TABLESTEP()`, and `FSE_MAX_SYMBOL_VALUE`.

## Integration Points
- `compress/fse_compress.c` implements the CTable, count normalization, normalized-count writer, and encoder APIs declared here.
- `common/fse_decompress.c` implements the DTable builder and workspace decompressor declared here.
- `common/huf.h` and `compress/huf_compress.c` use static FSE APIs to compress Huffman weights in table headers.
- zstd sequence compression uses these constants and tables for literal length, match length, and offset-code entropy coding.

## Risks
- Table layout is ABI-like inside the zstd implementation; changing header structs or sizing macros can break consumers that allocate opaque tables statically.
- The inline decoder has a fast unsafe path that assumes every transition reads at least one bit; callers must honor the DTable `fastMode` decision.
- Workspace formulas must stay synchronized with implementation scratch use or kernel decompression can fail with workspace or table-log errors.
- Encoding and decoding are LIFO relative to the bitstream, so custom users must reverse symbol order correctly.

## Test/Build Signals
- Kernel builds that include zstd compression and decompression validate declarations against implementations.
- FSE round-trip tests should cover normal distributions, low-probability `-1` symbols, RLE CTable construction, and table-log boundaries.
- Workspace-size tests should exercise `FSE_DECOMPRESS_WKSP_SIZE*()`, `FSE_BUILD_CTABLE_WORKSPACE_SIZE*()`, and `FSE_BUILD_DTABLE_WKSP_SIZE*()` against maximum symbol and table-log values.
