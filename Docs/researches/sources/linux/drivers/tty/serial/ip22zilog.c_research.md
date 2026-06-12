# Research: sources/linux/drivers/tty/serial/ip22zilog.c

## Purpose
This file implements the SGI IP22 Zilog Z8530 serial driver. It exposes the two on-board Zilog channels as `ttyS` serial-core ports, supports optional console output, and manages the device's timing-sensitive register access protocol.

## Important APIs and Data Structures
`struct uart_ip22zilog_port` embeds `struct uart_port`, caches the 16 Zilog write registers in `curregs`, tracks flags for console, modem status, deferred register updates, TX state, and reset state, and stores parity/break status. The static `ip22zilog_port_table` contains fixed channel B and channel A ports. `ip22zilog_pops` provides the serial-core callbacks. Helper macros map a `uart_port` to the MMIO `struct zilog_channel` layout from `ip22zilog.h`.

## Control Flow
Module init registers a `uart_driver` and platform driver. Probe maps the platform resource, prepares channel B and A with default register caches, installs the shared IRQ, and registers both UART ports. Register access goes through `read_zsreg()` and `write_zsreg()`, which insert IP22-required delays. Startup resets the chip once through channel A, loads cached registers, enables master interrupts, and enables RX/TX. The shared interrupt handler reads channel A register 3 for pending bits, services channel A and channel B RX, external-status, and TX events, then pushes TTY flip buffers as needed. RX reads status and data, maps parity/framing/overrun/break/sysrq into serial counters and TTY flags, and handles break removal. TX sends `x_char` or FIFO bytes one at a time and defers cached register reloads until the transmitter is idle. Termios converts baud and character settings into Zilog register fields and either loads them immediately or marks them held.

## Dependencies
The file depends on MIPS SGI platform headers, platform devices, serial core, console support, TTY flip buffers, sysrq, spinlocks, MMIO accessors, and the register definitions in `ip22zilog.h`.

## Integration Points
It binds to a platform device named `ip22zilog`, uses the platform IRQ and MMIO resource, registers `ttyS` ports on `TTY_MAJOR` minor 64, and optionally registers a `ttyS` console. It integrates with serial core for modem status, termios, transmit wakeups, and console device lookup.

## Risks
The hardware requires delays after register accesses, so removing or reordering `ZSDELAY()` calls can break IO. Cached register updates are intentionally deferred while TX is active; changing that path can corrupt active transmission. Console ports skip normal startup/shutdown semantics, so console and TTY open paths must remain compatible. The shared IRQ assumes register 3 from channel A describes both channels. Modem delta checks are hand-coded and easy to regress.

## Test and Build Signals
Build coverage requires SGI IP22/MIPS platform support, serial core, and optional `CONFIG_SERIAL_IP22_ZILOG_CONSOLE`. Runtime signals include both ports registering, interrupt-driven RX/TX, correct 9600 default setup, successful console writes before normal open, no stuck `REGS_HELD` state after TX idle, and stable operation despite the single-byte FIFO.
