# Research: sources/linux/lib/zstd/common/huf.h

## Purpose
`huf.h` declares the Huffman codec interface for zstd literals. It exposes compression and decompression table types, workspace constants, compression-table construction and serialization APIs, repeat-table controls, decoder selection hooks, and flags that tune BMI2, optimal depth, repeat preference, sampling, assembly, and fast decode behavior.

## Important APIs/Data Structures
- Constants include `HUF_BLOCKSIZE_MAX`, `HUF_TABLELOG_MAX`, `HUF_TABLELOG_DEFAULT`, `HUF_SYMBOLVALUE_MAX`, and compression/decompression workspace sizes.
- `HUF_CElt` is the opaque compression-table element type, with allocation macros such as `HUF_CTABLE_SIZE()` and `HUF_CREATE_STATIC_CTABLE()`.
- `HUF_DTable` is the decompression-table element type, with static X1/X2 DTable allocation macros.
- `HUF_flags_e` controls BMI2, optimal depth probing, repeat preference, incompressible sampling, assembly disablement, and fast decode disablement.
- `HUF_repeat` tracks whether a previous Huffman table cannot, might, or definitely can be reused.
- `HUF_CTableHeader` stores table log and maximum symbol value in the first table element.
- Key compression APIs include `HUF_buildCTable_wksp()`, `HUF_writeCTable_wksp()`, `HUF_compress1X_usingCTable()`, `HUF_compress4X_usingCTable()`, and the repeat-aware `HUF_compress1X_repeat()`/`HUF_compress4X_repeat()`.
- Key decompression APIs include `HUF_readStats_wksp()`, `HUF_readDTableX1_wksp()`, `HUF_readDTableX2_wksp()`, and the 1X/4X DTable decode functions.

## Control Flow
The compression path described here counts byte frequencies, optionally refines table depth, builds a canonical Huffman CTable, writes the table description, and then compresses literals through either one stream or four streams. Repeat-aware entry points may reuse a prior table when it is valid or preferred.

The decompression path selects X1 or X2 decoding with `HUF_selectDecoder()`, reads a serialized table into a DTable, then decodes one or four segments depending on the literal block format.

## Dependencies
- `zstd_deps.h` supplies `size_t`.
- `mem.h` supplies `U32` and basic integer aliases.
- Static FSE APIs from `fse.h` support Huffman weight table compression and decompression.
- The public zstd strategy enum is referenced by `HUF_OPTIMAL_DEPTH_THRESHOLD`.

## Integration Points
- `compress/huf_compress.c` implements the compression-side APIs declared here.
- zstd literal compression uses the repeat-aware APIs to encode literal blocks and maintain previous Huffman tables across blocks.
- zstd literal decompression uses the DTable builders and stream decoders declared here.
- The FSE decompressor provides workspace sizing for `HUF_readStats_wksp()` because Huffman table weights may be FSE-compressed.

## Risks
- The first `HUF_CElt` stores header metadata; callers must treat tables as opaque and not index directly without the `+1` payload offset.
- Workspace alignment and size requirements are strict, especially for kernel static/workspace allocation.
- Repeat-table states must be maintained carefully or literals may be encoded with a table the decompressor does not have.
- Table-log constants are hard limits; raising them past the absolute maximum is explicitly unsupported.

## Test/Build Signals
- Literal compression/decompression round trips should cover raw, RLE, one-stream, four-stream, repeat-table, and fresh-table cases.
- Builds with and without dynamic BMI2 and assembly support should compile with the same header contracts.
- Table serialization tests should validate `HUF_writeCTable_wksp()`, `HUF_readCTable()`, and zero-weight reporting.
