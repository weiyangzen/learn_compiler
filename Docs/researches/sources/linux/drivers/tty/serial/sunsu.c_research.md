# Research: sources/linux/drivers/tty/serial/sunsu.c

## Purpose
This file implements the Sun SU serial driver for SPARC keyboard, mouse, and serial ports built around PC-style UARTs such as 8250/16550-compatible devices. It supports UART autoconfiguration, standard serial-core TTY ports, serio keyboard/mouse paths, console output, firmware console matching, and Sun mouse baud detection.

## Important APIs and Data Structures
`struct uart_sunsu_port` embeds `struct uart_port` and stores cached interrupt, line-control, break, cflag, probe, and optional serio state. `enum su_type` distinguishes mouse, keyboard, serial, and absent ports. `uart_config[]` maps detected UART types to FIFO sizes and flags. Important callbacks live in `sunsu_pops`; probing uses `su_probe()`, `sunsu_autoconfig()`, `sunsu_kbd_ms_init()`, and `sunsu_init()`.

## Control Flow
Module init counts non-keyboard/mouse SU serial nodes, registers Sun serial minors, and registers the platform driver. Probe classifies the device by `/aliases`, maps registers, sets IRQ and clock, and either initializes a serio keyboard/mouse port or autoconfigures and registers a serial UART. Serial startup clears FIFOs and interrupt status, requests the appropriate IRQ handler, sets modem outputs, and enables receive/status interrupts. The serial IRQ drains RX, checks modem deltas, transmits queued bytes, and pushes flip buffers. Keyboard/mouse IRQs feed serio directly and use `suncore` baud cycling for mouse breaks. Termios computes divisor and programs LCR, DLL/DLM, FCR, interrupt masks, and read/ignore masks.

## Dependencies
The file depends on serial core, tty flip buffers, 8250 register definitions, SPARC Open Firmware resources, `suncore` helpers, optional serio support, console support, I/O and MMIO byte accessors, and shared IRQ handling.

## Integration Points
It binds `su`, `su_pnp`, and compatible `su` serial nodes, registers normal ports as `ttyS`, and registers keyboard/mouse devices with the serio subsystem when configured. It uses firmware aliases for keyboard/mouse classification and `sunserial_console_match()` plus `sunserial_console_termios()` for console selection and settings.

## Risks
The driver duplicates older 8250 probing logic and contains platform-specific workarounds for SPARC32 and specific UART revisions. Keyboard/mouse ports allocate standalone port structures while serial ports use the static array, so removal paths differ. Autoconfiguration can misidentify unusual clones. The serial console temporarily disables interrupts and preserves break status, so changes can affect sysrq/break behavior. Minor allocation depends on the counted number of serial, not serio, devices.

## Test and Build Signals
Build signals include `CONFIG_SERIAL_SUNSU`, optional `CONFIG_SERIO`, and optional console support. Runtime signals include correct UART type detection, `ttyS` registration for serial ports, serio registration for Sun keyboard/mouse, working RX/TX and modem interrupts, correct console output, mouse baud recovery, and clean unmap/remove handling.
