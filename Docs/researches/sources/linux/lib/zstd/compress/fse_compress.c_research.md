# Research: sources/linux/lib/zstd/compress/fse_compress.c

## Purpose
`fse_compress.c` implements the compression side of Finite State Entropy. It builds CTables from normalized symbol counts, serializes normalized counts, chooses table logs, normalizes histograms, provides an RLE CTable, and encodes byte streams with one or two FSE states into a bitstream.

## Important APIs/Data Structures
- `FSE_buildCTable_wksp()` constructs a compression table from normalized counters using caller-provided scratch memory.
- `FSE_NCountWriteBound()` and `FSE_writeNCount()` encode normalized distributions into compact headers.
- `FSE_optimalTableLog_internal()` and `FSE_optimalTableLog()` choose table depth from source size and alphabet size.
- `FSE_normalizeCount()` and fallback `FSE_normalizeM2()` map raw counts to signed normalized frequencies summing to `1 << tableLog`.
- `FSE_buildCTable_rle()` builds a degenerate table for repeated-symbol blocks.
- `FSE_compress_usingCTable()` and the generic body encode data using an existing CTable.
- `FSE_symbolCompressionTransform` from `fse.h` is populated with bit-cost and next-state deltas.

## Control Flow
CTable construction initializes the table header, computes cumulative symbol ranges, lays out low-probability symbols, spreads symbols across the state table using the FSE step, then fills the next-state table and per-symbol transform table.

Normalized-count writing emits table-log metadata, compresses runs of zero counters, and writes each adjusted counter into a small bit accumulator. It has a checked path for small buffers and a faster safe path when the caller provides the bound.

`FSE_normalizeCount()` computes scaled probabilities with one 64-bit division, handles low-probability symbols as either `-1` or `1`, adjusts the largest symbol for rounding error, and falls back to `FSE_normalizeM2()` in difficult distributions.

Data compression initializes two FSE states from the end of the input, encodes symbols in reverse order, flushes as needed based on bit-container capacity, writes terminal states, and closes the bitstream.

## Dependencies
- `hist.h` supplies histogram APIs used by higher-level callers and documented FSE flow.
- `bitstream.h` supplies bitstream writers.
- `fse.h` supplies table types, inline state transitions, constants, and workspace formulas.
- `error_private.h`, `debug.h`, `bits.h`, `mem.h`, and `zstd_deps.h` provide error handling, assertions, high-bit math, integer/memory helpers, and 64-bit division.

## Integration Points
- zstd sequence compression uses this code to encode literal-length, match-length, and offset-code distributions.
- `huf_compress.c` uses FSE to compress Huffman weight tables in compact headers.
- The decompressor in `fse_decompress.c` must exactly mirror `FSE_writeNCount()` and table construction semantics.

## Risks
- Normalized counters must sum correctly and preserve nonzero symbols; rounding mistakes can create undecodable tables.
- Low-probability `-1` handling changes DTable layout and header speed/size tradeoffs.
- The compressor encodes input in reverse order; altering initialization or loop alignment can break decoder expectations.
- Several optimized paths rely on workspace slack for eight-byte writes and on compile-time bit-container capacity assumptions.

## Test/Build Signals
- FSE round trips for varied histograms validate normalization, header writing, CTable construction, and bitstream encoding.
- Boundary tests should cover table-log min/max, single-symbol/RLE, all-symbols-once, low-probability-heavy inputs, and too-small destination buffers.
- Kernel builds with `ZSTD_DEPS_NEED_MATH64` validate 64-bit division availability.
