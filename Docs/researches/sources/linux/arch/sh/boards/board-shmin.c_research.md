# Research: sources/linux/arch/sh/boards/board-shmin.c

## Purpose
Implements compact board support for SHMIN by setting the architecture I/O base and programming two
raw registers that switch external pins into IRQ mode.

## Important APIs/Data Structures
Important items are the `PFC_PHCR` and `INTC_ICR1` register constants, `init_shmin_irq()`,
`shmin_setup()`, and the `mv_shmin` machine vector.

## Control Flow
Machine setup first sets the I/O port base through `__set_io_port_base()`. The IRQ initializer then
writes fixed values into the port-function and interrupt-control registers to select IRQ0-3 mode and
low-active polarity before asking the generic SH helper to install IRQ-mode pin handling.

## Dependencies
Depends on SH raw I/O helpers, the board-local `mach/shmin.h` constants, and machine-vector
infrastructure. There are no platform devices or richer drivers in this file.

## Integration Points
Integration is limited to early board bring-up: other SH code needs the correct I/O base and
external IRQ mode before normal drivers can function. This file provides exactly those board-
specific facts.

## Risks
The main risk is the complete reliance on magic register values without any validation. If the
hardware revision or expected polarity changes, the board can lose interrupts before the rest of the
kernel even starts meaningful work.

## Test/Build Signals
Build signals are the small machine vector and successful assembly of the board file. No tests are
embedded here.
