# Research: sources/linux/drivers/tty/serial/sunsab.c

## Purpose
This file implements a SPARC serial-core driver for Siemens SAB82532 DUSCC asynchronous serial channels. It supports paired channels per chip, Open Firmware discovery, shared Sun minor numbering, console setup, interrupt-driven RX/TX, modem status, and deferred register updates while the transmitter is active.

## Important APIs and Data Structures
`struct uart_sunsab_port` wraps `struct uart_port` with mapped SAB registers, IRQ flags, modem state, timeouts, interrupt masks, PVR bit assignments, channel shift, chip version, and cached register values. The driver uses `sunsab_pops`, `sunsab_reg`, global `sunsab_ports`, and register/status definitions from `sunsab.h`. Key functions include `receive_chars()`, `transmit_chars()`, `sunsab_interrupt()`, `sunsab_startup()`, `sunsab_shutdown()`, `sunsab_set_termios()`, `sunsab_init_one()`, and `sab_probe()`.

## Control Flow
Module init counts Open Firmware SAB channels, allocates the port table, registers minors, and registers the platform driver. Probe initializes two UART channels from one MMIO resource, maps channel registers, sets PVR/PCR state, matches consoles, and adds both ports. Startup requests a shared IRQ, resets FIFOs, configures CCR/MODE/RFC registers, powers up the chip, clears interrupt status, and unmasks selected events. Interrupt handling reads GIS and ISR registers, dispatches RX, modem status, and TX completion, then pushes flip buffers. Termios converts Linux cflags into SAB data-format and baud generator values, updates read/ignore masks, and defers register writes until TX idle.

## Dependencies
The file depends on SPARC Open Firmware platform data, serial core, tty flip buffers, console infrastructure, `suncore` helpers, SAB register definitions from `sunsab.h`, MMIO byte accessors, and shared IRQ handling.

## Integration Points
It binds nodes named `se` and `serial` compatible with `sab82532`, registers ports as `ttyS` through the Sun serial minor allocator, and can provide a `CONFIG_SERIAL_SUNSAB_CONSOLE` console using firmware-derived termios from `suncore`.

## Risks
Hardware register writes during active TX can emit garbage, so cached updates and `SAB82532_REGS_PENDING` ordering are critical. Timeout loops depend on baud-derived values and can stall on broken hardware. `sunsab_stop_rx()` appears to update `interrupt_mask0` but writes through the IMR0 register using the IMR1 cached value, which is a maintenance risk. Probe assumes two channels per device and shared IRQ semantics. Shutdown deliberately avoids powering down due to historic reboot hangs.

## Test and Build Signals
Build signals include successful compilation with `sunsab.h` and Sun serial-core exports. Runtime signals include detection of two ports per SAB node, stable `ttyS` minors, console output when configured, RX/TX interrupts, break/sysrq behavior, DCD/CTS/DSR changes, correct termios baud and parity programming, and clean unload/unmap of both channels.
