# Research: sources/linux/arch/m68k/68000/ints.c

## Purpose
Implements generic interrupt-controller setup for DragonBall-class non-MMU 68000 systems and populates the RAM vector table with syscall and interrupt entry points.

## Important APIs/Data Structures
Defines `process_int()`, `trap_init()`, `init_IRQ()`, `intc_irq_mask()`, `intc_irq_unmask()`, and `intc_irq_chip`. Uses DragonBall registers `ISR`, `IMR`, and `IVR`, plus `_ramvec` and m68k IRQ core helpers such as `irq_set_chip()` and `do_IRQ()`.

## Control Flow
`trap_init()` fills vectors 72-255 with `bad_interrupt`, installs `system_call` at vector 32, and binds hardware IRQ levels 65-71 to assembler stubs. `init_IRQ()` sets the interrupt base, masks all IRQs, and registers each Linux IRQ line with the local irq_chip. At runtime `process_int()` reads the pending-bit register, cheaply finds set bits in priority chunks, and calls `do_IRQ()` for each asserted source.

## Dependencies
Depends on assembler entry labels from `entry.S`, board vector memory exported by early boot, the generic Linux IRQ subsystem, and DragonBall register headers selected by SoC config.

## Integration Points
This file is the C-side partner of `entry.S`. `m68328.c` relies on `init_IRQ` through the machine setup path. All board IRQ consumers on this non-MMU family depend on the mask/unmask behavior implemented here.

## Risks
The interrupt-source scan is optimized and non-obvious; any register layout change or wrong IRQ numbering breaks dispatch. Several trap symbols are declared but not installed here, so other trap setup must remain consistent. Masking uses `1 << d->irq`, which assumes IRQ numbers map directly to controller bits.

## Test/Build Signals
Built as `ints.o` in the 68000 subdir. Validation signals are boot-time vector setup, timer IRQ delivery, and functioning peripheral interrupts on 68x328 boards.
