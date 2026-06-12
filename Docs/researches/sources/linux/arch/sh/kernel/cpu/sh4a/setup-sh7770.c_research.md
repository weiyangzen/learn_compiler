# Research: sources/linux/arch/sh/kernel/cpu/sh4a/setup-sh7770.c

## Purpose
Encodes SH7770 platform topology: ten serial ports, three TMU blocks, early-device publication, a large interrupt-controller map for on-chip multimedia and DMA hardware, and optional IRQ/IRL external pin modes.

## Important APIs/Data Structures
- Device descriptors cover `scif0-9` plus `tmu0-2`.
- `sh7770_devices[]` and `sh7770_early_devices[]` include the same set because all of those devices are relevant early.
- `vectors[]`, `groups[]`, `mask_registers[]`, and `prio_registers[]` define internal IRQ routing for timers, I2S, SRC, graphics, SPI, SCIF groups, and BBDMAC groups.
- `intc_irq_desc`, `intc_irl7654_desc`, and `intc_irl3210_desc` support external interrupt pin-mode selection.

## Control Flow
`plat_early_device_setup()` adds the early serial/timer devices. `sh7770_devices_setup()` later registers the same devices for normal probe. `plat_irq_setup()` masks external lines, forces IRL mode and SH-4 mode defaults, then registers the main SoC interrupt descriptor. `plat_irq_setup_pins(mode)` can reconfigure the external pins into IRQ or IRL banks with or without controller-managed masking.

## Dependencies
Uses the SH serial, timer, and interrupt frameworks plus generic platform-device helpers. The interrupt topology is tightly coupled to the SH7770 event-code map.

## Integration Points
Integrates with `sh-sci`, `sh-tmu`, and the SH INTC core. The grouped interrupt definitions surface how on-chip multimedia and DMA blocks are aggregated for the generic controller layer.

## Risks
The platform file centralizes a large amount of interrupt metadata; a single wrong vector or group member can break several peripherals. The early and late device lists intentionally overlap, so any change must preserve the registration ordering expected by boot console and timer code.

## Test/Build Signals
Build signal is successful SH7770 platform compilation. Runtime signals include all ten serial ports and TMUs probing, plus correct interrupt delivery for grouped sources like SCIF, BBDMAC, I2S, SRC, and graphics blocks.
