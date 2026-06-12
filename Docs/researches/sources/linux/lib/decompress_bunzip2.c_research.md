# Research: sources/linux/lib/decompress_bunzip2.c

## Purpose
This file implements a small bzip2 decompressor for kernel and preboot use. It can decompress from a memory buffer or through `fill`/`flush` callbacks.

## Important APIs/Data Structures
The main entry point is `bunzip2()` for linked builds, with `__decompress()` wrapping it in preboot builds. The core state is `struct bunzip_data`, which holds input buffering, bit-buffer state, CRC state, Huffman tables, selectors, and the decoded block buffer `dbuf`. Return constants such as `RETVAL_OK`, `RETVAL_LAST_BLOCK`, and `RETVAL_DATA_ERROR` describe decompression outcomes.

## Control Flow
`start_bunzip()` allocates and initializes `bunzip_data`, builds the CRC table, validates the `BZh` header, and allocates a block-sized intermediate buffer. `bunzip2()` allocates input/output buffers as needed, repeatedly calls `read_bunzip()` to emit decoded bytes, flushes output when callback mode is used, checks final CRC status, stores the consumed input position, and frees all temporary state.

## Dependencies
The file depends on kernel decompression memory helpers such as `malloc`, `free`, `large_malloc`, `large_free`, CRC constants, and the generic decompressor callback shape. It has a `PREBOOT` mode for code included directly by early boot decompression.

## Integration Points
`decompress.c` selects this decompressor for bzip2 magic when bzip2 support is enabled. Architecture preboot code can include it and call `__decompress()` with an explicit output length parameter.

## Risks
The decompressor manages several compressed-format invariants manually, including Huffman tables, CRC checks, and block-size-derived allocation. Corrupt inputs must not overrun `dbuf` or output buffers. Callback mode depends on `fill` and `flush` returning exact byte counts where required.

## Test/Build Signals
Signals include builds in linked and `STATIC` preboot modes, bzip2 known-good streams, CRC-corrupt streams, truncated input, invalid headers, callback streaming tests, and memory-allocation failure handling.
