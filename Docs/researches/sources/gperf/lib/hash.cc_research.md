# Research: sources/gperf/lib/hash.cc

## Purpose
`hash.cc` implements the single support-library hash routine used by gperf’s internal data structures. The file intentionally keeps the implementation tiny and dependency-light.

## Important APIs/Data Structures
The only exported API is `unsigned int hashpjw(const unsigned char *x, unsigned int len)`, declared in `hash.h`.
The function maintains two local accumulators, `h` and `g`, and implements the classic PJW hash described in the Dragon Book.

## Control Flow
The routine iterates over the byte sequence, left-shifts the rolling hash by four bits, adds the next byte, masks off high bits into `g`, and folds those bits back into `h` when nonzero. The loop continues until `len` reaches zero, then returns the accumulated hash value.

## Dependencies
The implementation includes `<hash.h>` and otherwise uses only primitive arithmetic and pointer incrementing. There are no dynamic allocations or project-local dependencies beyond the header declaration.

## Integration Points
`src/hash-table.cc` uses `hashpjw` to hash the selected-character signature stored in each `KeywordExt`.
Because `libgp.a` packages this file, the final `gperf` executable links it indirectly through `../lib/libgp.a`.

## Risks
The source comment explicitly notes that the function is not considered especially strong, only conventional.
Any change to the hash algorithm would alter collision behavior in `Hash_Table` and could change duplicate-detection performance characteristics.

## Test/Build Signals
The function is deterministic and side-effect free, so unit-level validation is straightforward: fixed byte sequences should always map to the same value.
In integration terms, successful duplicate detection in `src/hash-table.cc` is the downstream behavioral signal that this hash remains usable for the project’s workload.
