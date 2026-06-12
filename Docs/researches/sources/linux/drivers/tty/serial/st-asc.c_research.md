# Research: sources/linux/drivers/tty/serial/st-asc.c

## Purpose

`st-asc.c` implements the STMicroelectronics Asynchronous Serial Controller driver. It exposes up to eight `ttyAS` ports through Linux serial core, supports interrupt-driven RX/TX, optional serial console, console polling, pinctrl-based hardware-flow-control switching, optional manual RTS GPIO control, clock-based baud programming, OF probing, and suspend/resume.

## Important APIs/Data Structures

- Register definitions cover baud rate, TX/RX buffers, control, interrupt enable, status, guard time, timeout, FIFO reset, and retry registers.
- Bit definitions describe RX/TX status, parity/frame/overrun conditions, control-mode settings, stop bits, parity, FIFO enable, CTS enable, baud mode, timeout, and FIFO status.
- `struct asc_port` embeds `struct uart_port` and adds an RTS GPIO descriptor, clock, pinctrl handle, default/no-hardware-flow-control states, and flags for hardware flow control and forced mode-1 baud generation.
- `asc_ports[ASC_MAX_PORTS]` is the global port table used by OF probe and console lookup.
- `asc_uart_ops` is the serial-core operation table.
- `asc_uart_driver` registers the `ttyAS` namespace.

## Control Flow

Probe resolves a port from OF aliases, records `uart-has-rtscts` and `st,force-m1`, initializes the port, then calls `uart_add_one_port()`. Port initialization fills `uart_port` fields, maps the MMIO resource, initializes the spinlock, obtains and briefly enables the clock to read `uartclk`, and resolves required `default` plus optional `no-hw-flowctrl` pinctrl states.

Startup requests the IRQ, primes transmit handling, and enables RX interrupts. The IRQ handler reads status under the port lock, receives characters if RX buffer full is set, and transmits if the TX FIFO is half-empty and TX interrupts are enabled. Shutdown disables TX/RX interrupts and frees the IRQ.

RX reads the control mode to decide whether parity-error bits are meaningful, wakes a suspended tty when the IRQ is a wake source, drains RX while `ASC_STA_RBF` is set, folds RX buffer and status bits into one synthetic status word, updates serial counters, handles break and SysRq, applies read/ignore masks, inserts characters, and pushes the flip buffer. TX computes available FIFO room from status and uses `uart_port_tx_limited()`.

Termios clamps unsupported mark/space parity and unsupported CRTSCTS when hardware flow control is absent, refreshes `uartclk`, computes baud, stops the port, resets FIFOs, programs frame mode, stop bits, parity, hardware flow control, baud generator mode, timeout, read/ignore masks, and restarts the port. When flow control changes, it can switch pinctrl states and acquire/release an RTS GPIO for manual RTS control.

Console writes lock carefully around SysRq/oops contexts, disable ASC interrupts, poll characters out, wait for the FIFO to empty, restore interrupt enables, and unlock. PM enables the clock on `UART_PM_STATE_ON` and clears `ASC_CTL_RUN` before disabling the clock on `UART_PM_STATE_OFF`.

## Dependencies

The driver depends on serial core, tty flip buffers, platform/OF APIs, MMIO helpers, IRQ APIs, clocks, GPIO descriptors, pinctrl, delay/spinlock helpers, and console infrastructure. It matches OF compatible `st,asc`.

## Integration Points

Serial-core integration uses `asc_uart_driver`, `asc_uart_ops`, and `uart_add_one_port()`. Device-tree integration uses serial aliases or `ttyAS` aliases, `uart-has-rtscts`, `st,force-m1`, a memory resource, an IRQ, a clock, pinctrl states named `default` and optionally `no-hw-flowctrl`, and optional `rts` GPIO. Console integration uses `asc_console` behind `CONFIG_SERIAL_ST_ASC_CONSOLE`. PM integration uses `DEFINE_SIMPLE_DEV_PM_OPS()` and serial-core suspend/resume.

## Risks

Flow-control switching is subtle because hardware CTS/RTS mode, pinctrl state, and manual RTS GPIO ownership must remain synchronized with termios changes. The driver assumes a valid clock and pinctrl default state; missing resources fail probe. Baud mode switches at 19200 unless `st,force-m1` is set, so low-rate/high-rate calculations need hardware validation. RX parity bits are undefined in some 8-bit modes and are intentionally ignored; changes to mode handling can reintroduce false parity errors. Wakeup handling dereferences tty device state during RX, so wake-capable IRQ use depends on tty/runtime PM state being valid.

## Test/Build Signals

Build with `CONFIG_SERIAL_ST_ASC`, `CONFIG_SERIAL_ST_ASC_CONSOLE`, and `CONFIG_CONSOLE_POLL` to cover all conditional paths. Runtime tests should cover OF probe, clock acquisition, pinctrl lookup, IRQ RX/TX, baud and frame-mode changes, manual RTS GPIO mode, hardware RTS/CTS mode, transition between flow-control modes, console output during normal and oops-like contexts, suspend/resume, and wake-from-RX if configured by the platform.
