# Research: sources/linux/arch/x86/lib/csum-copy_64.S

## Purpose
Implements the 64-bit checksum-and-copy backend used for moving data while simultaneously producing an unfolded Internet checksum, with fault handling for both source and destination accesses.

## Important APIs/Data Structures
- Defines `csum_partial_copy_generic`.
- Uses local `source` and `dest` macros to attach user-access exception fixups and returns the checksum in `%eax`.
- Saves a set of callee-saved scratch registers to support wide unrolled loops.

## Control Flow
- The routine initializes the checksum, handles destination misalignment, then processes 64-byte blocks with eight 64-bit loads/add-with-carry steps followed by eight stores.
- Tail handling folds the 64-bit accumulator to 32 bits, then processes remaining 8-byte, 2-byte, and 1-byte fragments, rotating the result for odd-leading-byte cases.
- Any fault branches to `.Lfault`, which zeroes the return checksum and exits after register restore.

## Dependencies
- Includes linkage support and low-level asm/errno helpers.
- Wrapped by higher-level C APIs in `csum-wrappers_64.c`.

## Integration Points
- Used for checksum-plus-copy to and from user memory and for nocheck copies.
- Selected into 64-bit builds when generic checksum code is not used.

## Risks
- Interleaving add-with-carry arithmetic and fault-aware stores is delicate; wrong carry folding corrupts networking checksums.
- Fault handling here reports checksum failure by returning zero, so wrapper assumptions about zeroing/error propagation matter.

## Test/Build Signals
- Built when `CONFIG_GENERIC_CSUM` is not enabled on 64-bit x86.
- Runtime validation comes from networking checksum correctness and copy fault tests through the wrapper APIs.
