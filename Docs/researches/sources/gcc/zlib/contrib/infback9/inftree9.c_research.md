# Research: sources/gcc/zlib/contrib/infback9/inftree9.c

## Purpose
This file builds canonical Huffman decode tables for the deflate64 back-inflate implementation, mirroring zlib's main `inftrees.c` logic with method-9-specific tables and naming.

## Important APIs/Data Structures
- Exported function: `int inflate_table9(codetype type, unsigned short *lens, unsigned codes, code **table, unsigned *bits, unsigned short *work)`.
- Static lookup tables: `lbase`, `lext`, `dbase`, `dext`.
- Local working structures: per-bit `count[]`, `offs[]`, and mutable `code this`.
- Exposes `inflate9_copyright[]`.

## Control Flow
The function counts code lengths, derives minimum and maximum bit lengths, validates that the code set is neither oversubscribed nor illegally incomplete, and sorts symbols by bit length into the caller-provided `work` array. It then walks the canonical code space, creating root and subtable entries in the destination `code` array, replicating entries across unused prefix combinations, and allocating subtables when lengths exceed the root width.

The implementation tailors entry semantics to `CODES`, `LENS`, or `DISTS`, using different base/extra tables and end-of-block handling. It returns `0` on success, `-1` for invalid code sets, and `1` if the static `ENOUGH_*` storage assumptions are insufficient.

## Dependencies
- Includes `zutil.h` and `inftree9.h`.
- Consumed by `infback9.c`.
- Depends on `ENOUGH_LENS` and `ENOUGH_DISTS` matching the root-table choices used by callers.

## Integration Points
- Called whenever `infback9.c` needs fixed or dynamic decode tables.
- Shares the same `code` entry representation expected by `inffix9.h` and `inflate9.h`.
- `MAKEFIXED` in `infback9.c` uses it to regenerate fixed-code data.

## Risks
- The table-space bounds are fragile by design; changing caller root-bit sizes without updating `ENOUGH_*` can make valid streams fail with `1`.
- It assumes all input lengths are within `0..MAXBITS`; callers must sanitize beforehand.
- Because deflate64 is niche, this fork can drift from zlib's mainline Huffman-table fixes.

## Test/Build Signals
- Functional build signal is successful table construction for valid code sets and `-1` rejection for malformed ones.
- Regenerating fixed tables through `makefixed9()` is a useful consistency check.
- Runtime decoding of dynamic deflate64 blocks is the end-to-end validation path.
