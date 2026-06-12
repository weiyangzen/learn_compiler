# Research: sources/linux/lib/zlib_inflate/inffixed.h

## Purpose
`inffixed.h` contains precomputed decode tables for fixed-Huffman DEFLATE blocks. It is included inside `zlib_fixedtables()` so the static arrays have local scope.

## Important APIs/Data Structures
- `lenfix[512]` is the fixed literal/length decode table with 9 root bits.
- `distfix[32]` is the fixed distance decode table with 5 root bits.
- Entries are `code` structs from `inftrees.h`, using op/bits/val fields to encode literals, length bases, distance bases, end-of-block, and invalid markers.

## Control Flow
There is no runtime generation. `inflate.c` includes this header in a helper that assigns `state->lencode`, `state->lenbits`, `state->distcode`, and `state->distbits` to these arrays.

## Dependencies
It depends on `code` from `inftrees.h` being in scope at the inclusion site.

## Integration Points
Fixed-block decoding in `inflate.c` uses these tables instead of calling `zlib_inflate_table()`. This avoids rebuilding the standard fixed Huffman tables for every stream.

## Risks
The arrays are generated data; manual edits can easily corrupt fixed-block decoding. Because the header is included inside a function, moving it to file scope or including it in multiple contexts changes storage/lifetime behavior.

## Test/Build Signals
Streams containing fixed-Huffman blocks should decompress correctly. Build failures would occur if `code` is not visible at the include site.
