# Research: sources/linux/lib/zstd/decompress/huf_decompress.c

## Purpose

`huf_decompress.c` implements the Huffman decoder used by the Linux Zstandard decompression path. It reads serialized Huffman table descriptions, builds decode tables, and expands literal streams through 1-stream and 4-stream decoders. The file contains both generic fallback loops and optimized fast paths selected by build flags, runtime BMI2 availability, and table shape.

## Important APIs and Data Structures

- `HUF_readDTableX1_wksp()` and `HUF_readDTableX2_wksp()` parse compressed Huffman weights with `HUF_readStats_wksp()` and build decode tables into a caller-provided `HUF_DTable`.
- `HUF_decompress1X_DCtx_wksp()` and `HUF_decompress4X_hufOnly_wksp()` are the workspace-backed entry points that read a table from the compressed source and then decode payload bytes.
- `HUF_decompress1X_usingDTable()` and `HUF_decompress4X_usingDTable()` reuse a previously built `HUF_DTable`.
- `HUF_selectDecoder()` chooses X1 or X2 based on compressed-to-decompressed size ratio and a static timing table.
- `DTableDesc` is stored in the first `HUF_DTable` slot and records `maxTableLog`, `tableType`, and active `tableLog`.
- `HUF_DEltX1` stores one decoded byte plus the number of bits consumed. `HUF_DEltX2` stores a one- or two-byte decoded sequence, consumed bits, and sequence length.
- `HUF_DecompressFastArgs` packages four stream input pointers, output pointers, bit containers, table pointer, and bounds for the fast 4X loops.

## Control Flow

The high-level decompression path first validates trivial cases: empty output is rejected, `cSrcSize == dstSize` copies uncompressed literals, and `cSrcSize == 1` expands an RLE byte. Otherwise `HUF_selectDecoder()` chooses X1 or X2.

For table-building decode calls, the selected `*_DCtx_wksp()` function reads the table header from the beginning of `cSrc`, advances past the header, and invokes either 1X or 4X payload decoding. Reuse calls inspect `DTableDesc.tableType` and dispatch directly to X1 or X2 using the already populated table.

X1 table construction rescales weights up to `HUF_DECODER_FAST_TABLELOG` when possible, sorts symbols by weight, computes rank starts, and fills table entries with repeated `HUF_DEltX1` records. X1 decode loops call `BIT_lookBitsFast()`, emit one byte, and skip the entry's bit count.

X2 table construction sorts symbols and builds nested one- or two-symbol table entries. It uses `HUF_fillDTableX2()`, `HUF_fillDTableX2Level2()`, and `HUF_fillDTableX2ForWeight()` to populate entries that can decode two symbols when table space permits. X2 decode loops may write two bytes and advance by the entry length.

The 4X paths read a six-byte jump table holding the first three stream lengths, derive the fourth length from the remaining source size, initialize four bitstreams, decode four output segments in parallel, and verify all streams reach end-of-stream. When fast decode is enabled and conditions match, `HUF_DecompressFastArgs_init()` prepares a 64-bit little-endian fast loop; otherwise the fallback loop handles the stream.

## Dependencies

This file depends on Zstd common infrastructure: `zstd_deps.h` for memory operations, `compiler.h` for inline and target attributes, `bitstream.h` for `BIT_DStream_t`, `fse.h` and `huf.h` for entropy interfaces, `error_private.h` for error codes/macros, `zstd_internal.h` for shared constants, and `bits.h` for bit helpers such as `ZSTD_highbit32()` and `ZSTD_countTrailingZeros64()`.

The optimized paths depend on compile-time macros including `DYNAMIC_BMI2`, `ZSTD_ENABLE_ASM_X86_64_BMI2`, `HUF_DISABLE_FAST_DECODE`, `HUF_FORCE_DECOMPRESS_X1`, and `HUF_FORCE_DECOMPRESS_X2`. The assembly hook names are declared here but implemented elsewhere.

## Integration Points

`zstd_decompress.c` uses these APIs when loading dictionary entropy tables through `ZSTD_loadDEntropy()`. The block decompressor, via the shared `huf.h` interface, uses the 1X/4X entry points to decode compressed literals inside Zstd blocks.

Prebuilt `HUF_DTable` instances are shared through `ZSTD_entropyDTables_t` in the decompression context and digested dictionaries. The `flags` parameter carries runtime options such as BMI2 use, fast decode disabling, and assembly disabling from the higher-level decompressor.

## Risks

- The fast 4X loops assume 64-bit little-endian operation, sufficient source bytes per stream, and `HUF_DECODER_FAST_TABLELOG`. The initializer deliberately falls back when these assumptions do not hold.
- Stream size arithmetic around the jump table must catch overflows and segment overlap; corruption checks guard `length4`, output segment boundaries, and end-of-stream status.
- Workspace sizing is critical because table builders cast caller-provided memory to large workspace structs.
- X2 writes up to two bytes per table lookup, so tail handling must avoid writing beyond `pEnd`; `HUF_decodeLastSymbolX2()` contains special-case logic for the final byte.
- Build-time force macros can remove one decoder family, so callers must not assume both X1 and X2 are always present.

## Test and Build Signals

Relevant build signals are compile coverage across configurations with and without `DYNAMIC_BMI2`, x86-64 BMI2 assembly, and forced X1/X2 decoder modes. Runtime tests should include literal blocks using both 1X and 4X layouts, compressed, raw, and RLE literal cases, malformed jump tables, undersized workspaces, tiny inputs that trigger fallback, and dictionaries whose entropy tables are reused. Checksum or full-frame tests in higher layers are useful because Huffman corruption usually surfaces as `corruption_detected`, `srcSize_wrong`, or a later frame validation failure.
