# Research: sources/gcc/zlib/inftrees.c

## Purpose
This file builds canonical Huffman decode tables for inflate from arrays of code lengths. It is the shared table-construction backend for dynamic deflate blocks and for runtime generation of fixed tables.

## Important APIs/Data Structures
- `inflate_table()` is the sole exported internal function.
- It consumes `codetype`, the raw `lens[]` code lengths, caller-provided `work[]` scratch space, and a target `code` table pointer.
- Internal static arrays `lbase/lext` and `dbase/dext` define base values and extra-bit counts for length and distance symbols.

## Control Flow
`inflate_table()` first counts code lengths, derives minimum and maximum lengths, and validates whether the set is over-subscribed or incomplete. It then computes symbol offsets, sorts symbols by length into `work[]`, selects the proper base/extra tables for `CODES`, `LENS`, or `DISTS`, and incrementally emits root-table and sub-table entries into the caller-supplied `code` array. As it advances, it tracks how much of the shared table space is consumed and fails with `1` if the `ENOUGH_*` bounds are insufficient.

## Dependencies
- `zutil.h` and `inftrees.h` for internal type definitions and visibility macros.
- The `ENOUGH_LENS`, `ENOUGH_DISTS`, and `ENOUGH` constants in `inftrees.h` must remain consistent with the root-table bit widths chosen by callers.

## Integration Points
This function is called by `inflate.c` and `infback.c` to construct dynamic block tables, and by `fixedtables()` when fixed tables are built at runtime. It is one of the key internal seams in zlib's inflate implementation.

## Risks
- The `ENOUGH` bounds are derived from specific root-table sizes; changing caller bit widths without updating the constants can overflow the table buffer.
- Canonical-code construction is compact but subtle, especially around incomplete codes and sub-table creation.
- The routine assumes the caller already validated each `lens[]` entry is in `0..MAXBITS`.

## Test/Build Signals
- The embedded copyright string is intentionally kept in binaries.
- Detailed comments explain the `ENOUGH` derivation and are the main build-time signal for maintaining consistency with `inflate.c` and `infback.c`.
