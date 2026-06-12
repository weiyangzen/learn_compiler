# Research: sources/linux/arch/mips/lib/libgcc.h

## Purpose
- Defines MIPS-endianness-aware helper unions and types used by libgcc-compatibility routines such as wide integer multiply helpers.

## Important APIs/Data Structures
- `word_type`, `DWstruct`, `TWstruct`, `DWunion`, and on 64-bit MIPSr6 builds `ti_type` plus `TWunion` are the key data structures.
- Field ordering in the structs flips between big-endian and little-endian builds so helper code can reason about low/high words portably.

## Control Flow
- This header has no runtime flow; it only provides layout definitions used by C helpers that manipulate doubleword or quadword integers.

## Dependencies
- Depends on architecture byte-order definitions and on configuration selecting 64-bit MIPSr6 for the 128-bit `ti_type` path.

## Integration Points
- Used by `multi3.c` and potentially other libgcc-style helpers that need to decompose or reassemble multiword arithmetic values.

## Risks
- A layout mistake here silently breaks arithmetic helpers because all high/low word composition depends on the unions matching the ABI.

## Test/Build Signals
- Compile success and correct behavior of users such as `__multi3` are the practical signals.
