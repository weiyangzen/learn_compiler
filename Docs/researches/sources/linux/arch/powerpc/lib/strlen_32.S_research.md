# Research: sources/linux/arch/powerpc/lib/strlen_32.S

## Purpose
Provides a PPC32-optimized `strlen` implementation using word-at-a-time zero-byte detection instead of a naive byte loop.

## Important APIs/Data Structures
The exported symbol is `_GLOBAL(strlen)`. The main data trick is the classic `0x01010101`/`0x80808080` word masks that detect zero bytes and locate the first zero within a loaded word.

## Control Flow
The function first checks alignment. Aligned strings iterate in 32-bit loads until the zero-byte test hits; misaligned strings mask bytes before the true start address so they cannot produce a false terminator, then fall into the same detection logic and compute the final byte index with `cntlzw`.

## Dependencies
Depends on PowerPC assembly macros and cache/fetch alignment constants.

## Integration Points
Overrides the generic string-length primitive on 32-bit PowerPC and is exported for normal kernel linkage.

## Risks
Word-at-a-time byte-detection code is compact but notoriously non-obvious, so maintenance risk is mostly around accidental changes to the mask math or endian assumptions. Misaligned masking is another easy place for subtle off-by-one bugs.

## Test/Build Signals
The `EXPORT_SYMBOL(strlen)` line is the primary build signal. No dedicated test is present in the listed subset.
