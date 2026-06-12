# Research: sources/linux/arch/sparc/include/asm/mmu_context_32.h

## Purpose
Declares SPARC32 MM context lifecycle hooks and wires them into the generic Linux MMU-context framework.

## Important APIs/Data Structures
- `init_new_context`, `destroy_context`, `switch_mm`, and `activate_mm`.
- Includes `asm-generic/mm_hooks.h` and `asm-generic/mmu_context.h`.

## Control Flow
The generic MM layer calls these hooks when creating, destroying, or switching address spaces. `activate_mm` is implemented as a `switch_mm` alias for SPARC32.

## Dependencies
- Requires task and mm structure declarations from surrounding MM headers.

## Integration Points
Process creation, exit, and scheduler-driven address-space switching on SPARC32 all depend on these hooks.

## Risks
This file is declarative, but the hook contract is critical: wrong prototypes or macro naming would break the generic MM integration.

## Test/Build Signals
Build signal is successful SPARC32 MM subsystem compilation. Runtime signal is stable process context switching.
