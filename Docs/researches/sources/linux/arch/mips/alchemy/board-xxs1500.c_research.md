# Research: sources/linux/arch/mips/alchemy/board-xxs1500.c

## Purpose
This file provides MyCable XXS1500 board support. It establishes board identity, restart and power-off behavior, configures UART3 and USB power during setup, and registers the board-specific PCMCIA device with its memory windows.

## Important APIs/Data Structures
The relevant entry points are `get_system_type()`, `prom_putchar()`, `board_setup()`, and `xxs1500_dev_init()`.
The main data structures are `xxs1500_pcmcia_res[]` and the `xxs1500_pcmcia_dev` platform device that exposes PCMCIA I/O, attribute, and memory windows.

## Control Flow
`board_setup()` installs power-off and restart hooks, enables GPIO banks, forces the shared UART3/GPIO pin function into UART mode, enables UART3, and writes directly to the UART3 modem-control register to assert DTR, which the board uses as USB power control. Later, `xxs1500_dev_init()` sets interrupt types for the external GPIO lines used by PCMCIA and CompactFlash and registers the platform device array.

## Dependencies
The file depends on Alchemy GPIO and UART helpers, low-level system register access, interrupt type programming, and a board-specific `xxs1500_pcmcia` platform driver elsewhere in the tree.

## Integration Points
Its `prom_putchar()` ties into early boot output. The PCMCIA resource table is the handoff contract with the PCMCIA driver. The direct raw register write to UART3 is an implicit integration point with board wiring rather than a generic subsystem.

## Risks
The file contains direct hardware assumptions and very little abstraction. USB power relies on a UART control bit, which is easy to break during refactoring. `xxs1500_power_off()` is only a wait loop, so there is no real hardware power control.

## Test/Build Signals
`CONFIG_MIPS_XXS1500` builds this file. Runtime success should show the PCMCIA platform device and correct IRQ polarity for the configured GPIO interrupt lines.
