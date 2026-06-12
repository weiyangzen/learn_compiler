# Research: sources/linux/drivers/tty/serial/jsm/jsm_cls.c

## Purpose
This file implements the Classic-board `board_ops` backend for the Digi JSM driver. It programs Exar 16654-style UART registers, handles Classic interrupts, manages hardware/software flow control, moves data between UART FIFOs and JSM queues, and updates modem/break state.

## Important APIs and Data Structures
The exported object is `struct board_ops jsm_cls_ops`. It operates on `struct jsm_channel`, especially `ch_cls_uart`, `ch_flags`, read/error queues, modem state, FIFO trigger levels, and termios copies. The local `baud_rates` table maps termios `B*` constants to numeric rates for divisor programming.

## Control Flow
`cls_intr()` reads the Classic board poll register at `UART_CLASSIC_POLL_ADDR_OFFSET`; if work is pending, it scans active ports and calls `cls_parse_isr()`. `cls_parse_isr()` loops until a port reports no interrupt, servicing receive data/timeouts, transmit-ready, and modem changes. RX handling copies bytes and line-status errors into the channel's ring queues and updates parity, frame, break, and overrun counters. TX handling writes up to 32 bytes from the TTY xmit FIFO when FIFO-empty/low-water flags permit it. `cls_param()` programs baud, parity, stop bits, word length, interrupts, flow control mode, modem outputs, and initial modem status. Init/off and flush functions reset FIFO state and interrupt enables.

## Dependencies
The file depends on `jsm.h`, Linux serial register definitions, PCI device logging, TTY/kfifo helpers through `uart_port.state`, MMIO byte accessors, spinlocks, and `jsm_input()`/`jsm_check_queue_flow_control()` from shared JSM code.

## Integration Points
`jsm_driver.c` assigns `jsm_cls_ops` for Classic PCI IDs. Shared TTY code calls these ops for port initialization, parameter changes, break, receiver throttling, flushes, and TX draining. Interrupts are requested through the board op's `intr` function.

## Risks
Enhanced-register access requires temporarily writing `0xBF` to LCR and restoring the old LCR, so reordering can corrupt normal UART mode. FIFO trigger and flow-control programming are tightly coupled; incorrect settings can cause RX overrun or stalled TX. RX queue overflow intentionally drops oldest buffered data. `cls_parse_modem()` calls `uart_handle_dcd_change()` for DDSR in this source, which appears suspicious because CTS changes normally use `uart_handle_cts_change()`. The code includes documented hardware quirks around FIFO flushing and TX FIFO count behavior.

## Test and Build Signals
Build requires `CONFIG_SERIAL_JSM` and the shared JSM objects. Runtime signals include IRQs acknowledged only when the Classic poll register is nonzero, receive queues filling and draining through `jsm_input()`, TX wakeups when the xmit FIFO empties, correct baud divisor programming from `bd_dividend`, working CRTSCTS/IXON/IXOFF modes, and modem/break counters changing under line events.
