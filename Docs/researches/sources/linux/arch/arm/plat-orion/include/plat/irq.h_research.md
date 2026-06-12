# Research: sources/linux/arch/arm/plat-orion/include/plat/irq.h

## Purpose
This header exposes the minimal public entry point for initializing the main Orion interrupt controller block.

## Important APIs/data structures
- Single public API: `void orion_irq_init(unsigned int irq_start, void __iomem *maskaddr);`
- The parameters encode the two pieces the implementation needs:
  - the first Linux IRQ number in the controller's block
  - the MMIO address of the interrupt mask register

## Control flow
- The header implies a simple one-call initialization pattern in early platform setup:
  1. board or SoC code identifies the interrupt bank's mask register
  2. it chooses the Linux IRQ base for that bank
  3. it calls `orion_irq_init`
- Different Orion variants can call it multiple times if they have multiple 32-bit IRQ banks.

## Dependencies
- Depends on kernel MMIO types.
- Couples directly to the implementation in `irq.c`.

## Integration points
- `irq.c` provides the generic-chip setup behind this declaration.
- GPIO IRQ support in `gpio.c` sits conceptually on top of this controller, making this header part of the primary-to-secondary interrupt stack.
- Mach-specific IRQ init code uses this as the common platform layer boundary.

## Risks
- The API is intentionally thin, so correctness depends entirely on callers supplying the right `irq_start` and `maskaddr`.
- Misaligned IRQ-base choices would cause IRQ numbering overlap with other controllers.
- There is no declaration-level indication of bank width; callers must already know that the implementation configures 32 IRQ lines.

## Test/build signals
- Successful inclusion and linking against `irq.c` is the direct build signal.
- Runtime validation should confirm:
  - all 32 lines are masked on init
  - mask/unmask operations route to the expected register
  - multiple-bank setups do not overlap IRQ number ranges
