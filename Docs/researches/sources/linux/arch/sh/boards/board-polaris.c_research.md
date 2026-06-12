# Research: sources/linux/arch/sh/boards/board-polaris.c

## Purpose
Provides board setup for Polaris by configuring its external bus timing, registering Ethernet and
heartbeat devices, and installing an IPR-based interrupt controller description.

## Important APIs/Data Structures
Important elements are the `BCR2` and `WCR2` register macros, the SMSC911x and heartbeat platform
devices, `polaris_initialise()`, the `ipr_irq_table`, `ipr_irq_desc`, and `init_polaris_irq()`.

## Control Flow
The board init path runs at `arch_initcall` time: it registers dummy regulators, adjusts area-5 wait
states and bus width, and adds the Ethernet and heartbeat devices. IRQ setup later disables all
external interrupts in the board registers and registers an IPR controller description that maps
`IRQ0` and `IRQ1` into Linux IRQ semantics.

## Dependencies
Depends on fixed regulators, SMSC911x, heartbeat support, raw I/O register access, SH IPR interrupt-
controller helpers, and machine-vector infrastructure. The resource and register constants are all
board-specific.

## Integration Points
Integration touches early board timing setup, generic network and heartbeat drivers, and the SH
interrupt-controller core. The file is therefore both a platform-device descriptor and a board-local
IRQ controller specification.

## Risks
Risks are the hardcoded BSC register programming and the fact that interrupt setup is split between
board registers and `register_ipr_controller()`. If either side changes, the Ethernet or external
IRQ path can fail before higher-level drivers have any visibility into the problem.

## Test/Build Signals
Build signals are the `arch_initcall()` registration and `mv_polaris` machine vector. There are no
local tests in the file.
