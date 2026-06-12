# Research: sources/linux/drivers/tty/serial/jsm/jsm_tty.c

## Purpose
This file is the serial-core and tty-facing layer for the Digi JSM PCI serial driver. It maps `struct uart_ops` callbacks onto the board-specific `bd_ops` methods, manages per-channel open/close state, registers and removes `uart_port` instances, and drains JSM receive queues into the tty flip buffer.

## Important APIs and Data Structures
The central objects are `struct jsm_board`, `struct jsm_channel`, the global `linemap` bitmap for serial-core line allocation, and `jsm_ops`. Public functions used by the rest of the JSM driver are `jsm_tty_init()`, `jsm_uart_port_init()`, `jsm_remove_uart_port()`, `jsm_input()`, and `jsm_check_queue_flow_control()`. Modem state is cached in `ch_mostat` and `ch_mistat`; RX data and error bytes are held in `ch_rqueue` and `ch_equeue`.

## Control Flow
Board initialization allocates channel structures, assigns MMIO channel offsets, initializes locks and wait queues, and later creates one `uart_port` per active channel with `uart_add_one_port()`. Opening a port allocates RX/error queues, flushes device FIFOs, snapshots termios state, calls board `uart_init()` and `param()`, and updates carrier state. TX callbacks clear or set `CH_STOP` and delegate FIFO filling to `copy_data_from_queue_to_uart()`. RX handling computes pending queue bytes, honors throttling and `CREAD`, transfers bytes or byte/error pairs into the tty flip buffer, advances tails, and updates queue flow control.

## Dependencies
The file depends on Linux tty, tty flip-buffer, serial-core, PCI device logging, allocation helpers, and the JSM private header `jsm.h`. Hardware access is intentionally indirect through `struct board_ops`, including UART flush, parameter programming, receiver enable/disable, modem assertion, and software flow-control character emission.

## Integration Points
`jsm_driver.c` and board-specific JSM implementations call the exported init/remove and input helpers after PCI probe and interrupt processing. Serial core calls `jsm_ops` for open, close, termios, modem control, break, start/stop TX, and stop RX. The tty line discipline receives input via `tty_insert_flip_*()` and uses `uart_write_wakeup()` indirectly through board TX service.

## Risks
Line allocation uses a global bitmap; failure after `set_bit()` and before successful port registration can leak a line. `jsm_tty_open()` returns early on second queue allocation failure without freeing the first queue. `jsm_input()` assumes `ch->uart_port.state` is valid when called and depends on board interrupt code not racing queue pointers outside `ch_lock`. Flow-control thresholds are fixed around the internal ring size and may drop data if neither hardware nor software flow control is enabled.

## Test and Build Signals
Build signals come from `CONFIG_SERIAL_JSM` and successful linkage against the other JSM files that define `jsm_uart_driver`, `struct jsm_channel`, and board ops. Runtime signals include `/dev` ports appearing after `uart_add_one_port()`, successful open/close with DTR/RTS behavior, correct RX flag propagation for break/parity/frame errors, TX wakeups under load, and no stale linemap bits after PCI removal.
