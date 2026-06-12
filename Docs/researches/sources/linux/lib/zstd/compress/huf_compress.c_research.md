# Research: sources/linux/lib/zstd/compress/huf_compress.c

## Purpose
`huf_compress.c` implements Huffman literal compression for zstd. It builds canonical Huffman CTables from histograms, serializes/deserializes CTables, compresses table weights with FSE when profitable, encodes literals into one or four bitstreams, and supports repeat-table heuristics for block-to-block compression.

## Important APIs/Data Structures
- `nodeElt` represents a Huffman tree node with count, parent, symbol byte, and bit length.
- `HUF_CompressWeightsWksp`, `HUF_WriteCTableWksp`, `HUF_buildCTable_wksp_tables`, and `HUF_compress_tables_t` partition caller workspace for FSE weight compression, table serialization, tree building, histograms, and temporary CTables.
- `HUF_CStream_t` is the custom Huffman bitstream writer with two containers for dependency-reduced encoding.
- Public functions include `HUF_writeCTable_wksp()`, `HUF_readCTable()`, `HUF_getNbBitsFromCTable()`, `HUF_buildCTable_wksp()`, `HUF_estimateCompressedSize()`, `HUF_validateCTable()`, `HUF_compress1X_usingCTable()`, `HUF_compress4X_usingCTable()`, `HUF_compress1X_repeat()`, and `HUF_compress4X_repeat()`.
- Utility APIs include `HUF_readCTableHeader()`, `HUF_cardinality()`, `HUF_minTableLog()`, and `HUF_optimalTableLog()`.

## Control Flow
Compression begins in `HUF_compress1X_repeat()` or `HUF_compress4X_repeat()`, which call `HUF_compress_internal()`. That function validates sizes and workspace, optionally tries a preferred repeat table, samples large suspected-incompressible inputs, builds a histogram, handles single-symbol RLE, rejects likely incompressible data, validates a previous table if requested, and then either reuses the old table or builds a new one.

New table construction chooses a Huffman depth with `HUF_optimalTableLog()`, builds a sorted node list with `HUF_sort()`, constructs an unlimited-depth tree with `HUF_buildTree()`, enforces the maximum bit depth with `HUF_setMaxHeight()`, and converts the result into a canonical CTable with `HUF_buildCTableFromTree()`.

Table serialization converts bit lengths to weights and tries `HUF_compressWeights()`, which uses FSE to encode the weights. If FSE is not worthwhile, weights are emitted as packed 4-bit raw values.

Literal encoding uses `HUF_compress1X_usingCTable_internal_body()` for one stream. It selects unroll and fast-flush parameters by table log and word size, encodes symbols in reverse order, and closes with a one-bit end marker. Four-stream compression reserves a six-byte jump table, compresses three equal-sized segments plus a final remainder, and stores the first three compressed sizes as little-endian 16-bit lengths.

## Dependencies
- `hist.h` supplies byte histograms and largest-count heuristics.
- Static FSE APIs from `fse.h` compress Huffman weight headers.
- `bitstream.h`, `mem.h`, `bits.h`, `compiler.h`, `zstd_deps.h`, and `error_private.h` supply bit operations, endian writes, high-bit math, target attributes, memory wrappers, and error handling.
- `huf.h` declares the public Huffman API, flags, repeat state, and table layout.

## Integration Points
- zstd literal compression calls the repeat-aware 1X or 4X functions depending on block/literal mode.
- Decompression-side Huffman code must read the exact CTable format written here and decode the bitstream layout including four-stream jump tables.
- FSE compression is embedded specifically for compact Huffman weight headers.
- Repeat state integrates with zstd block compressor state so later blocks can reuse a prior literal table.

## Risks
- Workspace alignment and union reuse are delicate; insufficient workspace or wrong alignment returns errors or can invalidate scratch assumptions.
- Canonical code generation depends on sorted counts, max-height repair, and rank-value assignment; small changes can produce incompatible tables.
- Fast Huffman bitstream paths rely on tight output bounds, table-log limits, and word-size-specific unrolling.
- Repeat-table heuristics must only reuse tables that can encode all nonzero symbols in the new histogram.
- Four-stream output sizes are limited to 16-bit jump-table entries for the first three segments.

## Test/Build Signals
- Literal round trips should cover new table, repeat table, forced repeat preference, RLE, incompressible rejection, one-stream, and four-stream output.
- Table serialization tests should cover FSE-compressed weights, raw 4-bit weights, zero weights, and `HUF_readCTable()` reconstruction.
- Boundary tests should include maximum symbol value, maximum table log, small destination buffers, small workspaces, and dynamic BMI2 flag dispatch.
