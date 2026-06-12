# Research: sources/linux/arch/mips/include/asm/floppy.h

## Purpose
Architecture specific parts of the Floppy driver. It primarily provides compile-time definitions and declarations for other architecture code.

## Important APIs/Data Structures
Inline helpers include `fd_cacheflush()`. The macro surface is anchored by `MAX_BUFFER_SECTORS`, `FLOPPY0_TYPE`, `FLOPPY1_TYPE`, `FDC1`, `N_FDC`, `N_DRIVE`, `EXTRA_FLOPPY_PARAMS`.

## Control Flow
Runtime behavior is mostly expressed through small inline helpers such as `fd_cacheflush()`. These helpers select between hardware paths, barriers, register accesses, or feature-dependent cases using direct conditionals rather than a large state machine.

## Dependencies
Direct dependencies are `asm/io.h`, `floppy.h`.

## Integration Points
Any MIPS architecture code needing these constants, types, or declarations integrates through this header.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Inline low-level helpers can spread ordering or hazard bugs across every caller if a barrier, cache, or status-register rule is wrong.

## Test/Build Signals
The header is 41 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions.
