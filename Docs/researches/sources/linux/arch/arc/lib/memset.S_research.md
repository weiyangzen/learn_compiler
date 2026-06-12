# Research: sources/linux/arch/arc/lib/memset.S

## Purpose
Provides the ARCompact/ARC700 implementation of `memset()` and `memzero()`.

## Important APIs/Data Structures
- Exports `memset` and `memzero`.
- Uses a `SMALL` threshold to choose between word-fill and byte-fill strategies.

## Control Flow
- Detects whether a short bytewise path is preferable.
- For larger regions, it aligns the destination, replicates the byte into a 32-bit pattern, and issues word stores in a loop.
- `memzero` tail-calls `memset` after rewriting arguments to pass fill byte `0`.

## Dependencies
- Selected only for `CONFIG_ISA_ARCOMPACT`.
- Depends on ARC short/long instruction scheduling and loop registers.

## Integration Points
- Supplies generic kernel clearing/fill operations on ARC700-class cores.

## Risks
- Alignment bookkeeping is compact and easy to misread; small off-by-one errors would corrupt adjacent bytes.
- As with other hand-written assembly, endian and pipeline assumptions are implicit.

## Test/Build Signals
- Runtime tests should cover tiny fills, aligned and unaligned destinations, and `memzero` tail-call behavior.
- Build signal is successful ARCompact assembly and linkage.
