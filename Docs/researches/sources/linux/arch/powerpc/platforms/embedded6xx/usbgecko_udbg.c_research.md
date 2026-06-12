# Research: sources/linux/arch/powerpc/platforms/embedded6xx/usbgecko_udbg.c

## Purpose
Implements an ultra-early `udbg` console over the USB Gecko EXI adapter for GameCube and Wii systems. It bypasses the normal EXI layer and talks straight to the memcard-slot serial hardware.

## Important APIs/Data Structures
Defines the EXI transaction helper `ug_io_transaction()`, character TX/RX paths like `ug_putc()` and `ug_getc()`, probe/init routines `ug_udbg_init()` and `udbg_init_usbgecko()`, and low-level state in `ug_io_base`. It also publishes `udbg_putc/getc/getc_poll` handlers once the adapter is detected.

## Control Flow
Initialization finds or early-maps the EXI register block, probes for adapter presence, and if successful installs the `udbg` hooks. Runtime output polls the transmit FIFO before sending bytes, normalizes newline handling, and runtime input polls the receive FIFO with bounded retry loops.

## Dependencies
Depends on fixed EXI register semantics, OF resource lookup for late init, early ioremap support for very early init, and the generic `udbg` debug-console API. It intentionally avoids the regular EXI subsystem to remain usable before full driver bring-up.

## Integration Points
Invoked from `gamecube.c` through `ug_udbg_init()` and available for earlier paths through `udbg_init_usbgecko()`. It is a debugging aid layered alongside Flipper/Hollywood platform support rather than part of normal device enumeration.

## Risks
Because it bypasses the EXI framework and hardcodes protocol words, it can conflict with other EXI users or break if adapter timing differs. Busy-wait polling also means early-console usage can stall boot paths if the adapter behaves unexpectedly.

## Test/Build Signals
Build signal is successful inclusion when `CONFIG_USBGECKO_UDBG` is enabled. Runtime signal is visible early boot output and responsive character input on a connected USB Gecko, both before and after normal OF-based initialization.
