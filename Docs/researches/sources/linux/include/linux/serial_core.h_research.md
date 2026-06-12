# Research: sources/linux/include/linux/serial_core.h

## Purpose
`serial_core.h` defines the kernel serial core interface shared by UART controller drivers, TTY integration code, consoles, and low-level polling users such as kgdb. It is a contract header: it describes callback responsibilities, the central `struct uart_port` state, modem/status flags, counters, and helper wrappers used by serial drivers.

## Important APIs/data structures
- `struct uart_ops` is the hardware-driver operation table. It covers transmit/receive control, modem control, break handling, startup/shutdown, buffer flushing, termios and line discipline changes, power management, resource request/release, autoconfiguration, ioctl handling, and optional console polling.
- `struct uart_port` is the core per-port object. It stores MMIO/PIO accessors, IRQ and clock details, FIFO size, masks for readable/ignored status, counters, console and sysrq state, RS485 and ISO7816 settings, GPIO helpers, driver private data, and the associated `uart_ops`.
- `struct uart_icount` records modem and data-path event counts such as `cts`, `rx`, `tx`, `frame`, `overrun`, `parity`, `brk`, and `buf_overrun`.
- `enum uart_iotype`, `upf_t`, and `upstat_t` model port I/O style, user-visible and core-only port flags, and mutable runtime status bits.
- Inline helpers such as `uart_port_set_cons()` and `uart_port_lock*()` encapsulate updates to console pointers and port lock handling.

## Control flow
The serial core calls `uart_ops` methods as the TTY line is opened, configured, used, throttled, and closed. A typical path is resource setup via `request_port()`/`config_port()`, hardware activation with `startup()`, termios programming with `set_termios()`, transmit and receive callbacks driven under `port->lock`, and final `shutdown()` plus resource release. Optional console polling methods provide an interrupt-free path for kgdb. `uart_port` also offers per-driver override callbacks for common operations such as divisor calculation and IRQ handling.

## Dependencies
This header depends on core kernel locking, console, TTY, interrupt, printk, scheduler, mutex, sysrq, and UAPI serial definitions. It references `struct serial_rs485`, `struct serial_iso7816`, `struct gpio_desc`, `struct serial_port_device`, `struct serial_struct`, and other serial/TTY structures supplied elsewhere.

## Integration points
UART drivers embed or allocate `struct uart_port`, provide a `struct uart_ops`, set port flags and capabilities, and register with serial core code outside this header. TTY code consumes the termios, throttling, and buffer-management contract. Console support uses `uart_console()` and the `cons` field. RS485/ISO7816 code integrates through per-port config callbacks and stored capability masks.

## Risks
Many callbacks have strict locking and sleepability requirements documented in the header; violating them can deadlock, sleep in atomic context, or race IRQ handlers. The `UPF_*` flags intentionally mirror user-visible `ASYNC_*` bits for a range, so changing masks can break ABI. `uart_port.status` has a specific multi-lock update rule. Console and sysrq fields are sensitive because they can be used from unusual contexts.

## Test/build signals
Build coverage comes from serial drivers that include this header and from configuration combinations such as `CONFIG_SERIAL_CORE_CONSOLE` and `CONFIG_CONSOLE_POLL`. Useful signals include compiler type checks for callback signatures, sparse bitwise checks for `upf_t`/`upstat_t`, serial console boot tests, TTY open/close and termios tests, kgdb polling builds, and runtime validation of IRQ, flow-control, RS485, and sysrq behavior.
