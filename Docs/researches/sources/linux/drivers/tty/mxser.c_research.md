# Research: sources/linux/drivers/tty/mxser.c

## Purpose

`mxser.c` implements the MOXA Smartio/Industio PCI multiport serial driver. It registers `ttyMI*` ports for supported MOXA boards, manages 16550A and MOXA MUST-enhanced UART behavior, handles shared PCI interrupts, and exposes serial configuration, modem control, flow control, and board-specific operation-mode ioctls.

## Important APIs/Data Structures

- PCI ID table entries encode port count and high-baud capability using `MXSER_NPORTS()` and `MXSER_HIGHBAUD`.
- MOXA-specific ioctl commands `MOXA_SET_OP_MODE` and `MOXA_GET_OP_MODE` configure RS232/RS422/RS485 modes on MU860 hardware.
- MUST UART constants define enhanced register banks, good-data mode, FIFO/watermark registers, software flow-control control, and interrupt identification values.
- `struct mxser_port` wraps a `tty_port`, board pointer, UART I/O address, optional op-mode I/O address, FIFO watermarks, UART type, xon/xoff char, cached IER/MCR/FCR, interrupt counters, timeout, status masks, FIFO size, and port spinlock.
- `struct mxser_board` stores board index, number of ports, IRQ, interrupt-vector I/O address, MUST hardware ID, max baud, and a flexible array of ports.
- `mxser_ops` supplies tty operations, and `mxser_port_ops` supplies carrier/DTR/RTS/activate/shutdown callbacks.

## Control Flow

Module init allocates and registers a dynamic raw tty driver named `ttyMI`, then registers the PCI driver. PCI probe finds a free board index, allocates a board with the required number of ports, enables the PCI device, requests I/O regions for UARTs and interrupt vector, fills per-port base addresses, initializes hardware with `mxser_initbrd()`, requests a shared IRQ, registers each tty port, and stores board driver data.

`mxser_initbrd()` detects MUST hardware, sets board max baud, initializes MU860 RS232 default mode, initializes each tty port, optionally enters MUST enhanced mode, sets port type and FIFO characteristics, initializes spinlocks, and disables interrupts before the ISR is installed.

Open sets `tty->driver_data` and delegates to tty-port open. Activation allocates the xmit buffer, clears FIFOs, checks UART presence, clears interrupt registers, initializes MCR/IER, programs termios through `mxser_change_speed()`, enables interrupts, and asserts DTR/RTS through tty-port callbacks. Close and hangup delegate to tty-port helpers; shutdown disables interrupts/FIFOs, drops modem control, and frees transmit buffers.

Writes enqueue bytes into the tty-port kfifo and start TX when flow-control state permits. Interrupt handling loops over board vector bits with a pass limit, locks each active port, and calls `mxser_port_isr()`. The port ISR reads IIR/LSR, receives characters through either MUST good-data mode or classic UART RX handling, updates modem counters and CTS flow state, transmits queued bytes while THR is empty, and clears stale data when no tty is attached.

Termios changes set baud divisors, line control, FIFO trigger levels, hardware/software flow control, read/ignore status masks, and MUST XON/XOFF hardware state. Ioctls expose line-status empty checks, modem-input wait, operation mode, serial info, and input interrupt counters.

## Dependencies

- Linux PCI managed resource APIs, IRQ API, tty core, tty ports, kfifo-backed xmit buffers, serial core definitions, modem-control ioctls, and capability checks.
- Port I/O accessors `inb()`/`outb()` for UART registers and MOXA board vector/opmode registers.
- Standard UART register layout plus MOXA MUST enhanced register behavior.

## Integration Points

- Exposes `ttyMI` devices with default major `174`.
- Integrates with Linux tty modem-control and flow-control semantics through `tty_port_set_cts_flow()`, carrier checks, delta modem wait queues, throttle/unthrottle, and wait-until-sent handling.
- Board-specific RS485/RS422 mode selection is available through MOXA private ioctls for MU860 hardware.
- PCI remove unregisters tty devices, destroys ports, and frees the board index bitmap.

## Risks

- The shared interrupt loop relies on vector bits, nested pass limits, and per-port spinlocks; incorrect vector handling can either miss interrupts or spin excessively.
- MUST and non-MUST UART paths differ in receive and transmit handling; feature changes must preserve both hardware classes.
- Baud handling supports custom divisors and high-baud exceptions; invalid termios or serial-info changes can leave stale speed state if not carefully encoded.
- Flow-control behavior spans tty flags, UART AFE, software XON/XOFF registers, CTS interrupt handling, and manual start/stop paths.
- `MOXA_SET_OP_MODE` uses private ioctls rather than generic RS485 ioctls and returns `-EFAULT` for unsupported hardware, which may surprise callers.

## Test/Build Signals

- Build requires PCI, tty, serial register definitions, and port-I/O support.
- Runtime probe should create `ttyMI*` devices for each PCI board port and successfully request the board IRQ.
- Functional tests should cover open/close activation, RX/TX interrupt service, CTS/RTS flow control, custom baud and BOTHER divisors, TIOCMIWAIT/TIOCGICOUNT modem counters, MU860 op-mode ioctls, and removal cleanup while ports are idle and active.
