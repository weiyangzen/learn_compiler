# Research: sources/linux/lib/zstd/common/fse_decompress.c

## Purpose
`fse_decompress.c` implements the FSE decode-table builder and workspace-based byte-symbol decompressor. It reconstructs DTables from normalized counters, decodes FSE bitstreams into output bytes, and provides BMI2-aware dispatch hooks used by zstd decompression and Huffman weight decoding.

## Important APIs/Data Structures
- `FSE_buildDTable_wksp()` is the exported workspace DTable builder.
- `FSE_decompress_wksp_bmi2()` is the exported workspace decompression entry point.
- `FSE_buildDTable_internal()` fills `FSE_decode_t` entries after laying out symbols according to normalized counters.
- `FSE_decompress_usingDTable_generic()` decodes a bitstream with two `FSE_DState_t` states and chooses either `FSE_decodeSymbol()` or `FSE_decodeSymbolFast()`.
- `FSE_DecompressWksp` contains the normalized counter array before the remaining workspace is divided between DTable storage and DTable-builder scratch space.

## Control Flow
`FSE_decompress_wksp_bmi2()` selects the BMI2-specialized body when dynamic BMI2 is enabled and requested; otherwise it calls the default body. The body reads normalized counts with `FSE_readNCount_bmi2()`, rejects table logs above `maxLog`, reserves the DTable inside the caller-provided workspace, and builds the DTable through `FSE_buildDTable_internal()`.

`FSE_buildDTable_internal()` first initializes the DTable header and low-probability symbols, then spreads symbols across the decode table using either the optimized no-lowprob path or the general high-threshold path. It finally computes `nbBits` and `newState` for each table cell from `symbolNext`.

`FSE_decompress_usingDTable_generic()` initializes two decode states, emits up to four decoded symbols per main loop, reloads the bitstream at statically chosen points, then drains the tail until the bitstream reports overflow/completion.

## Dependencies
- `bitstream.h` provides `BIT_DStream_t`, initialization, reload, and bit reads.
- `fse.h` provides table types, inline decode-state operations, limits, and workspace formulas.
- `error_private.h` supplies `ERROR()`, `CHECK_F()`, and error classification.
- `zstd_deps.h`, `mem.h`, and `bits.h` supply memory copy/write helpers and `ZSTD_highbit32()`.
- `compiler.h` provides force-inline and BMI2 target annotations.

## Integration Points
- Called by zstd block decompression when decoding sequence entropy tables.
- Called by Huffman table-stat readers through `HUF_READ_STATS_WORKSPACE_SIZE`, because Huffman weights may be FSE-compressed.
- Shares the DTable memory layout with inline functions in `fse.h`; no separate object abstraction exists.

## Risks
- `normalizedCounter` must sum exactly to `1 << tableLog`; otherwise table spreading can fail or corrupt decode entries.
- The optimized spread path deliberately writes eight-byte chunks into workspace with extra slack; workspace sizing must include the documented overwrite allowance.
- The fast decode path is only valid when the generated DTable says `fastMode`; bypassing that check can corrupt output.
- Tail handling depends on precise `BIT_reloadDStream()` states, so small or malformed compressed inputs are sensitive boundary cases.

## Test/Build Signals
- FSE decompression round trips should cover low-probability symbols, no-lowprob distributions, and table logs near `FSE_MIN_TABLELOG` and `FSE_MAX_TABLELOG`.
- Corruption tests should cover bad normalized counts, too-large table logs, too-small output buffers, and too-small workspaces.
- BMI2 and non-BMI2 builds should both compile; runtime dispatch should produce identical decompressed output.
