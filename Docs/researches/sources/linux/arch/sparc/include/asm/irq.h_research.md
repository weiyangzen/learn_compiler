# Research: sources/linux/arch/sparc/include/asm/irq.h

## Purpose
Architecture wrapper for SPARC interrupt definitions.

## Important APIs/Data Structures
- Includes `irq_64.h` or `irq_32.h` based on target architecture.
- Adds no extra structures or functions itself.

## Control Flow
Compile-time dispatch selects the interrupt model appropriate for the target kernel build.

## Dependencies
- Depends on `__arch64__` selection.

## Integration Points
Any generic include of `<asm/irq.h>` reaches this wrapper and then the architecture-specific IRQ contract.

## Risks
Minimal locally; the correctness burden sits in the selected sub-header.

## Test/Build Signals
Build signal is successful inclusion from both SPARC32 and SPARC64 code paths.
