# Research: sources/linux/arch/arm/plat-orion/irq.c

## Purpose
This file provides the shared initialization logic for an Orion main interrupt bank. It wraps the generic IRQ-chip framework around a 32-bit mask register.

## Important APIs/data structures
- Single public function: `orion_irq_init(unsigned int irq_start, void __iomem *maskaddr)`.
- Internal generic-IRQ objects:
  - `struct irq_chip_generic *gc`
  - `struct irq_chip_type *ct`
- Uses standard generic chip callbacks:
  - `irq_gc_mask_clr_bit`
  - `irq_gc_mask_set_bit`

## Control flow
- Initialization flow is compact and linear:
  1. write `0` to `maskaddr` to mask all interrupts
  2. allocate one generic IRQ chip covering `irq_start ... irq_start+31`
  3. bind mask/unmask helpers to the chip type
  4. call `irq_setup_generic_chip` with `IRQ_MSK(32)` and level-triggered semantics
- There is no custom IRQ handler here; this file sets up the mask/unmask infrastructure and leaves dispatch to the generic core and higher-level platform code.

## Dependencies
- Depends on the Linux generic IRQ-chip framework, MMIO access, and platform declaration from `plat/irq.h`.
- Includes OF headers, though this file's implementation does not directly use device tree data.
- Related to `gpio.c`, which builds secondary GPIO IRQ handling on top of primary Orion IRQ lines.

## Integration points
- This file is the implementation of the API declared in `include/plat/irq.h`.
- SoC-specific IRQ setup code can call it once per hardware interrupt bank.
- GPIO interrupt support assumes parent IRQ lines initialized by platform IRQ code like this exist and are routable.

## Risks
- The code assumes exactly 32 lines per bank through `IRQ_MSK(32)`.
- There is no explicit error handling after `irq_alloc_generic_chip`; failures would propagate poorly if allocation returns an unexpected value.
- Passing the wrong mask register base would make all later mask/unmask operations silently target the wrong hardware block.

## Test/build signals
- Build signal is straightforward: successful compilation and linkage against generic IRQ support.
- Runtime validation should confirm:
  - all lines are masked immediately after init
  - unmasking a line sets the corresponding bit in the mask register
  - multiple calls for separate banks create non-overlapping IRQ ranges
