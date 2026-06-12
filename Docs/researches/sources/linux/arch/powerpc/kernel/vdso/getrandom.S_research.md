# Research: sources/linux/arch/powerpc/kernel/vdso/getrandom.S

## Purpose
This file provides the assembly vDSO entry wrapper for `getrandom()`, bridging the exported PowerPC ABI symbol to the C helper implementation.

## Important APIs/Data Structures
- Macro `cvdso_call` creates a conservative two-frame call wrapper.
- Exported symbol `__kernel_getrandom` calls `__c_kernel_getrandom`.
- The wrapper preserves LR and, on PPC64, the TOC/GOT register `r2`.

## Control Flow
The wrapper allocates two minimal stack frames, saves call-state registers, branches to the C helper, restores saved state, converts a negative kernel-style return into the user-visible convention by negating `r3` and setting the summary overflow condition, then returns.

## Dependencies
- The actual implementation lives in `vgetrandom.c` and generic common vDSO helpers it calls.
- Relies on PowerPC ABI stack and TOC conventions via macros from `asm/ppc_asm.h`.

## Integration Points
- Exported from the vDSO image as the user-mode `getrandom` fast path entry.
- Works with `vgetrandom-chacha.S` and generic common code providing the underlying random generation support.

## Risks
- Wrapper correctness is ABI-sensitive: stack frame shape, TOC preservation, and error conversion must match user-mode expectations exactly.
- Any mismatch with the called C helper signature breaks silently at runtime.

## Test/Build Signals
- Linked into both 32-bit and 64-bit vDSO images when the Makefile includes getrandom support.
- Runtime validation is successful user-space `getrandom()` operation through the vDSO path.
