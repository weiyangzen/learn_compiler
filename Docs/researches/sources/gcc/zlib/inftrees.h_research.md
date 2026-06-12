# Research: sources/gcc/zlib/inftrees.h

## Purpose
This private header defines the decode-table entry format and the sizing constants used by the inflate table builder.

## Important APIs/Data Structures
- `typedef struct code` stores `op`, `bits`, and `val` for each decode-table entry.
- `ENOUGH_LENS`, `ENOUGH_DISTS`, and `ENOUGH` bound the total number of `code` entries required for dynamic tables.
- `codetype` distinguishes generic code-length tables, literal/length tables, and distance tables.
- `inflate_table()` is declared here for internal callers.

## Control Flow
The header has no runtime control flow, but its comments define the semantics of `code.op` values and the assumptions behind the `ENOUGH` constants that `inflate_table()` and its callers rely on.

## Dependencies
- Including files must already have zlib base types in scope through the internal header stack.
- The constant rationale explicitly references the example program `examples/enough.c` from the broader zlib distribution.

## Integration Points
This header is shared by `inftrees.c`, `inflate.c`, `infback.c`, and `inffast.c`. It is the contract that keeps decode-table production and consumption aligned.

## Risks
- The `ENOUGH` constants are not generic proofs; they are calibrated to specific root-table sizes and must be revisited if callers change those choices.
- Misinterpreting `code.op` meanings would break all decode logic downstream.

## Test/Build Signals
- The extensive comment block on entry format and `ENOUGH` sizing is the primary maintenance signal.
- Successful compilation across the inflate sources validates that the private table contract remains consistent.
