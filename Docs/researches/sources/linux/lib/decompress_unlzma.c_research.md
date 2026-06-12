# Research: sources/linux/lib/decompress_unlzma.c

## Purpose
This file implements a compact LZMA decompressor adapted for kernel and preboot decompression. It includes the range decoder, probability model, dictionary writer, and match/literal state machine.

## Important APIs/Data Structures
The primary entry is `unlzma()`, with `__decompress()` in preboot mode. Key structures include `struct rc` for range decoding, `struct lzma_header` for properties, dictionary size, and output size, `struct writer` for output/dictionary state, and `struct cstate` for LZMA state plus repeated distances. Large probability arrays are indexed by constants such as `LZMA_BASE_SIZE`, `LZMA_LIT_SIZE`, and `LZMA_IS_MATCH`.

## Control Flow
`unlzma()` initializes input buffering and range-coder state, reads and validates the LZMA header, decodes `lc`, `lp`, and `pb`, endian-converts sizes, allocates output and probability arrays, initializes probabilities, and then loops until the declared output size is reached. Each symbol chooses `process_bit0()` for literals or `process_bit1()` for matches/repetitions; writer helpers emit bytes or copy from prior dictionary data. On completion it optionally flushes the remaining dictionary buffer and frees temporary memory.

## Dependencies
The file depends on decompressor memory helpers, Linux compiler attributes, basic integer types, and `fill`/`flush` callback semantics. It has no dependency on a separate LZMA library in this source.

## Integration Points
`decompress.c` selects `unlzma()` for LZMA magic when enabled. Preboot users include the file and call `__decompress()`, which adjusts the input length according to the surrounding boot decompression convention.

## Risks
The decoder trusts header-derived dictionary and output sizes for allocation and loop bounds. Corrupt probability streams can trigger dictionary-distance checks or EOF errors. Callback flushing changes dictionary wrap behavior, so both buffered-output and direct-output modes need coverage. Manual endian conversion and position tracking are easy places for regressions.

## Test/Build Signals
Signals include linked and preboot builds, valid LZMA streams with small and large dictionaries, corrupt headers, invalid distances, truncated input, callback flushing, and exact output-size termination tests.
