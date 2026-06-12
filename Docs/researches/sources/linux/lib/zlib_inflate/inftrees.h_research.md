# Research: sources/linux/lib/zlib_inflate/inftrees.h

## Purpose
`inftrees.h` defines the decode-table entry format and declares the dynamic Huffman table builder used by inflate.

## Important APIs/Data Structures
- `code` is a compact 4-byte decode-table entry with `op`, `bits`, and `val`.
- `ENOUGH` and `MAXD` size the inflate state's code-table arena for worst-case dynamic tables.
- `codetype` distinguishes code-length, literal/length, and distance tables.
- Declares `zlib_inflate_table()`.

## Control Flow
The header has no runtime control flow; it describes how table entries encode literals, links to sub-tables, length/distance bases, end-of-block, and invalid codes.

## Dependencies
It relies on basic C integer types and is included by `inflate.h`, `inflate.c`, `inffast.c`, and `inftrees.c`.

## Integration Points
`struct inflate_state` embeds `code codes[ENOUGH]`; both slow and fast decode paths interpret `code.op` values according to the comments here. The table builder in `inftrees.c` is the only writer of dynamic entries.

## Risks
Changing `code` size or op encoding affects memory use and all decode loops. `ENOUGH` is a safety bound; reducing it risks table overflow on valid streams.

## Test/Build Signals
Compile-time users validate the type and declaration. Dynamic-block tests and fuzzed Huffman table inputs validate the op encoding and arena sizing.
