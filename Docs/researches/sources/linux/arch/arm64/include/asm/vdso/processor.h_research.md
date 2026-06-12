# Research: sources/linux/arch/arm64/include/asm/vdso/processor.h

## Purpose
- Supplies the vDSO-local `cpu_relax()` primitive for ARM64.

## Important APIs/data structures
- `cpu_relax()` emits `yield` with a memory clobber.

## Control flow
- There is no state machine; spinning code in the vDSO calls this helper to issue a polite processor hint.

## Dependencies
- Depends only on the ARM64 assembler accepting `yield`.

## Integration points
- Used by generic vDSO loops that need an arch-defined relax primitive.

## Risks
- Very small surface area; the main risk is using a hint instruction not supported by the intended execution context.

## Test/build signals
- Compile-time only and typically exercised indirectly by vDSO seqlock retry loops.
