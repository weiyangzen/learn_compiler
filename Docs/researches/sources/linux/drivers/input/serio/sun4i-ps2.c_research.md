# Research: sources/linux/drivers/input/serio/sun4i-ps2.c

## Purpose
This file is a platform driver for the Allwinner sun4i/A10 PS/2 controller. It turns memory-mapped PS/2 hardware into a serio port that keyboard or mouse protocol drivers can use.

## Important APIs/Data Structures
`struct sun4i_ps2data` holds the serio port, device pointer, register base, clock, IRQ, and spinlock. Serio callbacks are `sun4i_ps2_open`, `sun4i_ps2_close`, and `sun4i_ps2_write`. Platform callbacks are `sun4i_ps2_probe` and `sun4i_ps2_remove`, and the IRQ path is `sun4i_ps2_interrupt`.

## Control Flow
Probe allocates `sun4i_ps2data` and `struct serio`, maps registers, enables the clock, requests the IRQ, initializes the serio identity as `SERIO_8042`, and registers the port. Open programs line error interrupts, resets FIFOs, calculates clock divisors, and enables the PS/2 bus and interrupt. The interrupt handler reads line/FIFO status, converts parity/frame/timeout conditions into serio flags, drains received bytes, and acknowledges status. Writes poll TX readiness until timeout.

## Dependencies
The driver depends on platform resources, MMIO accessors, clocks, IRQ APIs, the serio core, and an OF match for `allwinner,sun4i-a10-ps2`.

## Integration Points
Device tree supplies the compatible node, memory resource, IRQ, and clock. The serio core binds downstream PS/2 keyboard or mouse drivers after the port is registered.

## Risks
Clock divisor calculation assumes a usable parent clock and fixed sample/serial rates. The write path busy-waits up to ten seconds, which is long for a low-level callback. Interrupt status clearing must preserve hardware semantics or bytes/errors can be lost.

## Test/Build Signals
Build is through `module_platform_driver(sun4i_ps2_driver)`. Runtime signals include a registered serio port named from the platform device, correct IRQ delivery, successful clock enable, and downstream PS/2 device binding.
