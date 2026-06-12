# Research: sources/linux/drivers/tty/serial/timbuart.c

## Purpose
Implements the Timberdale FPGA UART platform driver as a single serial-core port named `ttyTU`. It provides interrupt-driven RX/TX, CTS/RTS modem control, fixed hardware baud-index programming, FIFO flushing, and module/platform registration for devices named `timb-uart`.

## Important APIs/Data Structures
The private object is `struct timbuart_port`, embedding `struct uart_port`, a bottom-half `tasklet_struct`, `usedma`, `last_ier`, and the platform device pointer. The key `uart_ops` are `timbuart_startup()`, `timbuart_shutdown()`, `timbuart_start_tx()`, `timbuart_stop_tx()`, `timbuart_stop_rx()`, `timbuart_set_termios()`, `timbuart_get_mctrl()`, `timbuart_set_mctrl()`, `timbuart_flush_buffer()`, and resource callbacks. `baudrates[]` maps requested speeds to the byte written into `TIMBUART_BAUDRATE`.

## Control Flow
Probe allocates one `timbuart_port`, fills serial-core fields, obtains the MMIO and IRQ resources, initializes the tasklet, registers `timbuart_driver`, and adds the single port. Startup flushes RX, acknowledges pending status, enables RX and CTS interrupts, then requests a shared IRQ. The hard IRQ checks `TIMBUART_IPR`, snapshots `TIMBUART_IER`, disables interrupts, and schedules the tasklet. The tasklet locks the port, reads `TIMBUART_ISR`, handles TX, CTS deltas, and RX, then writes the rebuilt interrupt-enable mask.

TX is tasklet-driven: `start_tx()` only schedules the tasklet, `timbuart_handle_tx_port()` sends bytes while the hardware is not full, clears TX flags, re-enables `TXBAE` when more bytes remain, and wakes serial core below `WAKEUP_CHARS`. RX drains bytes while `RXDP` is set, inserts them as `TTY_NORMAL`, flushes the tty buffer, and handles RX overflow by flushing RX and incrementing `icount.overrun`.

## Dependencies
Depends on Linux platform-device, IRQ, serial-core, tty flip-buffer, MMIO accessors, tasklets, and the local register definitions in `timbuart.h`. It assumes serial-core kfifo helpers for transmit buffering and resource management through `platform_get_resource()`/`platform_get_irq()`.

## Integration Points
Registers a `uart_driver` with driver name `timberdale_uart`, device name `ttyTU`, major `204`, minor `192`, and one port. Binds to the platform driver name `timb-uart` and exports `MODULE_ALIAS("platform:timb-uart")`. Serial-core integration is through `uart_add_one_port()` and `uart_remove_one_port()`, with memory reservation and ioremap happening in `request_port()`.

## Risks
The driver registers and unregisters its `uart_driver` inside each device probe/remove while `nr` is one, so it assumes a single device instance. The IRQ path disables all UART interrupts until the tasklet restores them, making tasklet starvation or missed status handling visible as receive/transmit stalls. `timbuart_tx_chars()` does not increment `port->icount.tx`, despite debug output reporting it. Baud selection rounds up to the first supported table entry and falls back to index zero for unsupported high rates, which may surprise callers.

## Test/Build Signals
Build requires the Timberdale UART config and `timbuart.h`. Runtime signals include successful platform probe, `/dev/ttyTU0` creation, shared IRQ request success, RX flip-buffer delivery, TX wakeups below `WAKEUP_CHARS`, CTS delta wakeups on `delta_msr_wait`, and clean tasklet kill plus driver unregister on remove.
