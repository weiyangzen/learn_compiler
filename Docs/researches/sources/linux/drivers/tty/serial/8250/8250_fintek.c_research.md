# Research: sources/linux/drivers/tty/serial/8250/8250_fintek.c

## Purpose
`8250_fintek.c` is a Fintek Super I/O helper for already discovered 8250 UARTs. It identifies Fintek logical devices by probing Super I/O configuration ports, associates Fintek private data with a `uart_8250_port`, configures IRQ sharing/trigger mode and FIFO depth, and installs RS-485 and baud-clock handlers where supported.

## Important APIs/Data Structures
`struct fintek_8250` stores chip id, Super I/O base port, logical-device index, and unlock key. Low-level helpers `sio_read_reg()`, `sio_write_reg()`, and `sio_write_mask_reg()` access Super I/O registers after `fintek_8250_enter_key()`. Public entry `fintek_8250_probe()` is exported to the surrounding 8250 probing path. Important callbacks are `fintek_8250_rs485_config()` and `fintek_8250_set_termios()`.

## Control Flow
`fintek_8250_probe()` calls `probe_setup_port()`, which tries known config ports (`0x4e`, `0x2e`) and unlock keys, checks vendor/chip IDs, derives the valid LDN range, and searches logical devices for one whose configured I/O address matches the UART. Once found, it configures IRQ mode based on Linux IRQ trigger type, enables larger FIFOs when available, allocates persistent private data, and installs RS-485 and termios hooks according to chip id.

## Dependencies
The code uses raw x86-style I/O port access (`inb`/`outb`), Super I/O region locking via `request_muxed_region()`, IRQ trigger inspection, serial core termios helpers, and the common 8250 internals.

## Integration Points
It integrates with the generic 8250/PNP path rather than registering a bus driver itself. RS-485 support appears through `uart_port.rs485_config`, and high baud rates are exposed by changing Fintek UART clock-source registers before delegating to `serial8250_do_set_termios()`.

## Risks
Super I/O probing is sensitive to unlock keys and shared config ports; failing to release regions or exit config mode would affect other devices. Baud-clock switching is chip-specific and can reject unsupported baud rates by restoring the old termios speed. RS-485 polarity constraints are stricter than the generic API.

## Test/Build Signals
Build signal is successful compilation with Fintek support in the 8250 stack. Runtime signals include `fintek_8250_probe()` returning 0 for matching I/O ports, correct IRQ mode programming, correct 128-byte FIFO enablement on supported chips, RS-485 ioctl behavior, and successful high-speed baud selection.
