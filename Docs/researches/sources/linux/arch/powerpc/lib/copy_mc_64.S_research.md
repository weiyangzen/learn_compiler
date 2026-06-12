# Research: sources/linux/arch/powerpc/lib/copy_mc_64.S

## Purpose
This file implements `copy_mc_generic`, a 64-bit PowerPC copy routine derived from the Power7 user-copy path but adapted for machine-check tolerant copying where the caller needs an exact remaining-byte count after faults.

## Important APIs/Data Structures
The public API is `copy_mc_generic`, exported as GPL-only. Internal structure comes from the `err1`, `err2`, and `err3` exception-table macros plus the `r7` "bytes remaining" register that tracks progress across all phases.

## Control Flow
The routine first handles very short copies, then aligns the source to 8 bytes with byte/halfword/word copies. Large transfers use a saved-register 128-byte loop, followed by 64-byte, 32-byte, 16-byte, and sub-16-byte tails. On bulk-load/store faults, the code unwinds saved registers and falls back to a byte-at-a-time retry loop so it can return the exact remaining count. Success returns `0`; failure returns the uncompleted length from `mfctr`.

## Dependencies
It depends on PowerPC exception-table support, register-save frame conventions from `asm/ppc_asm.h`, and `-EFAULT` semantics from `asm/errno.h`.

## Integration Points
The makefile includes it in `obj64-y`. The routine is positioned as the generic machine-check-safe copy backend that higher-level memory-copy-with-recovery code can call.

## Risks
Correct remaining-length reporting depends on `r7` and CTR bookkeeping staying consistent across all alignment, bulk, and fallback paths. Because the code retries bytewise after faults, any bookkeeping bug would misreport progress rather than fail loudly.

## Test/Build Signals
The only explicit signal in this file is the `EXPORT_SYMBOL_GPL(copy_mc_generic)` contract. There is no local selftest; validation comes from architecture build inclusion and exception-table instrumentation.
