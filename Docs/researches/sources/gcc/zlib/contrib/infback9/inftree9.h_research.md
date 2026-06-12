# Research: sources/gcc/zlib/contrib/infback9/inftree9.h

## Purpose
This header defines the Huffman decode-table representation and table-size contracts used by the deflate64 tree builder.

## Important APIs/Data Structures
- `typedef struct { unsigned char op; unsigned char bits; unsigned short val; } code;`
- Size constants: `ENOUGH_LENS`, `ENOUGH_DISTS`, `ENOUGH`.
- `codetype` enum: `CODES`, `LENS`, `DISTS`.
- Function declaration: `inflate_table9(...)`.

## Control Flow
The comments describe how `code` entries are interpreted during decoding: literal, table link, length/distance with extra bits, end-of-block, or invalid code. They also explain why the `ENOUGH_*` constants are derived from exhaustive searches based on caller root-table widths.

## Dependencies
- Paired with `inftree9.c` and consumed by `inflate9.h`/`infback9.c`.
- Independent of application-facing zlib APIs despite living in the contrib tree.

## Integration Points
- Supplies the binary contract for all decode tables in the deflate64 implementation.
- The `ENOUGH` constant sizes the `codes[]` buffer inside `struct inflate_state`.

## Risks
- The header explicitly warns application code not to depend on it.
- Root-table-width changes in callers require coordinated recalculation of `ENOUGH_*`; otherwise the whole decoder can become unsafe or fail valid inputs.
- The `code` layout is compact and performance-oriented, so accidental padding or type changes would break all generated tables.

## Test/Build Signals
- Correct compilation across the deflate64 files is the static signal.
- Table-construction and block-decode tests are needed to validate that `ENOUGH_*` remains sufficient.
