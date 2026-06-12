# Research: sources/linux/drivers/tty/serial/jsm/jsm_neo.c

## Purpose
This file implements the Neo-board `board_ops` backend for the Digi JSM driver. It programs Exar 17C158-style UART registers, handles Neo extended interrupts, implements hardware/software flow control, moves burst data between UART FIFOs and JSM queues, manages modem signals, and handles break/flush operations.

## Important APIs and Data Structures
The exported object is `struct board_ops jsm_neo_ops`. The code operates on `struct jsm_channel` fields such as `ch_neo_uart`, ring queues, cached LSR, modem state, FIFO thresholds, and counters. `jsm_offset_table` maps port numbers to the low byte of the Neo interrupt poll register. `neo_pci_posting_flush()` forces posted MMIO writes to complete by reading a non-destructive device ID location.

## Control Flow
`neo_intr()` reads the 32-bit Neo interrupt summary at `UART_17158_POLL_ADDR_OFFSET`, decodes pending ports and three-bit interrupt types, and dispatches RX timeout, RX line status, TX ready, and modem/flow events. `neo_parse_isr()` loops on a per-port ISR, servicing RX, TX, XON/XOFF detection, hardware flow-control state changes, and modem changes. `neo_parse_lsr()` handles line-status driven RX/errors and TX-ready conditions. RX first tries burst copies from `txrxburst` when FIFO data has no error, then falls back to byte-by-byte copying with line-status tracking. TX uses `kfifo_out_linear_ptr()` and `memcpy_toio()` to write bursts to `txrxburst`. `neo_param()` programs baud, line format, interrupts, start/stop chars, flow control, low-baud RX trigger adjustments, modem outputs, and initial modem state.

## Dependencies
The file depends on `jsm.h`, serial register constants, TTY/kfifo state via serial core, PCI logging, MMIO accessors, spinlocks, and shared JSM functions `jsm_input()` and `jsm_check_queue_flow_control()`.

## Integration Points
`jsm_driver.c` assigns `jsm_neo_ops` for Neo PCI and PCIe device IDs. Shared JSM TTY code uses the ops table for init, shutdown, parameter updates, break, flow-control throttling, queue flushing, XON/XOFF sends, and transmit draining.

## Risks
The Neo path contains several hardware quirks: RX FIFO count is adjusted by a fudge factor, burst reads are capped for pSeries behavior, and unknown interrupt types are tolerated. Flow-control programming requires zeroing EFR before writing enhanced bits. Posted MMIO writes need explicit flushes after modem, receiver, XON/XOFF, and break changes. Incorrect queue-space handling can drop data or desynchronize read/error queues. Interrupt decoding has a loop guard, suggesting malformed summaries are possible under load.

## Test and Build Signals
Build requires the JSM composite object and Neo register definitions in `jsm.h`. Runtime signals include nonzero Neo interrupt summaries, RX data reaching `jsm_input()`, TX bursts draining the TTY FIFO with wakeups, XON/XOFF state changing `CH_STOP`, CRTSCTS and IXON/IXOFF programming EFR/IER/FIFO triggers, working modem updates, and no persistent bogus-interrupt or queue-overrun diagnostics under stress.
