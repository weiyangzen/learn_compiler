# Research: sources/linux/include/linux/serial_8250.h

## Purpose
This header declares the 8250/16550 UART core integration interface. It provides platform data, private 8250 port state, registration helpers, interrupt/console/setup hooks, and optional platform setup stubs.

## Important APIs/Data Structures
`struct plat_serial8250_port` describes platform-provided UART resources and callbacks. `struct uart_8250_ops` customizes IRQ and timer setup. `struct uart_8250_em485` stores emulated RS-485 timer state. `struct uart_8250_port` embeds `struct uart_port` and adds 8250-specific saved registers, capabilities, bugs, DMA, GPIO modem controls, divisor callbacks, RS-485 callbacks, and overrun backoff work. APIs include `serial8250_register_8250_port()`, `serial8250_unregister_port()`, suspend/resume helpers, early setup, termios/startup/shutdown/PM helpers, IRQ handling, RX/TX helpers, console setup/write/exit, and ISA configurator registration.

## Control Flow
Platform or bus drivers fill a `uart_8250_port` or `plat_serial8250_port` and register it with the 8250 core. The core initializes defaults, starts the port, handles interrupts with `serial8250_handle_irq()` or locked variants, processes RX/TX characters, manages modem status, and exposes console behavior when configured. Optional early setup supports early console paths.

## Dependencies
The header includes errno, serial core, serial register definitions, and platform device support. Console and SoC-specific helpers are gated by `CONFIG_SERIAL_8250_CONSOLE` and `CONFIG_SERIAL_8250_RT288X`.

## Integration Points
It integrates platform, PCI, early console, console, DMA, GPIO modem-control, RS-485, and serial core code around the common 8250 UART implementation.

## Risks
The port structure caches hardware registers with read-clear bits, so save masks must be used correctly. Callback locking requirements, especially divisor writes under the port lock, must be respected. Registration ties drivers to the 8250 core ABI, and disabled SoC helper stubs return `-ENODEV`.

## Test/Build Signals
Build signals include 8250 core, console, and SoC-specific configurations. Runtime signals include successful port registration, interrupt-driven RX/TX, modem status changes, suspend/resume, early console output, RS-485 timing, and overrun backoff behavior.
