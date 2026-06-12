# Research: sources/linux/net/nfc/nci/uart.c

## Purpose
This file implements the `N_NCI` tty line discipline for NCI over UART. It provides a transport-neutral registry for NCI UART subdrivers, sends queued NCI skbs through tty write callbacks, receives raw byte streams from tty drivers, reconstructs NCI packets, and hands complete frames to the registered subdriver.

## Important APIs and Data Structures
- `nci_uart_register()` and `nci_uart_unregister()` manage `nci_uart_drivers[]`, the global table indexed by `nu->driver`.
- `nci_uart_set_config()` changes tty baud rate and RTS/CTS flow-control settings.
- `nci_uart_ldisc` registers the line discipline operations for `N_NCI`.
- `struct nci_uart` instances contain the tty pointer, registered ops, TX queue, current partial TX skb, RX skb, packet length, RX lock, and write work.
- TX state bits `NCI_UART_SENDING` and `NCI_UART_TX_WAKEUP` serialize write work and remember wakeups during active sends.

## Control Flow
When the line discipline opens, `nci_uart_tty_open()` verifies a tty write operation, clears `disc_data`, sets large receive room, and flushes pending bytes. Userspace selects a concrete NCI UART driver through `NCIUARTSETDRIVER`; `nci_uart_set_driver()` copies the registered template, initializes queues/work/locks, calls the driver `open()` callback, obtains the module reference, and stores it in `tty->disc_data`.

Transmit uses `nci_uart_send()` to enqueue an skb and schedule `nci_uart_write_work()`. The worker calls optional `tx_start()`, writes as much as the tty accepts, saves a partially written skb in `nu->tx_skb`, restarts if a wakeup arrived, and calls optional `tx_done()` when the queue drains.

Receive is handled by `nci_uart_tty_receive()`, which locks `rx_lock` and calls `nci_uart_default_recv_buf()`. The default decoder allocates an skb, reads the NCI control header, derives packet length with `nci_plen()`, copies chunks until complete, and passes the skb to `nu->ops.recv()`.

## Dependencies
The file depends on tty line-discipline APIs, workqueues, skbuff queues, NCI core helpers (`nci_skb_alloc()`, `nci_plen()`), and the NCI UART ABI (`N_NCI`, `NCIUARTSETDRIVER`, `NCI_UART_DRIVER_MAX`). It exports registration/configuration helpers for vendor transport modules.

## Integration Points
Vendor-specific UART NCI drivers register a `struct nci_uart` template with `open`, `close`, and `recv` callbacks. Userspace attaches the `N_NCI` line discipline to a tty and uses the ioctl to bind the selected driver. The NCI core sends through `nu->ops.send`, which this file sets to `nci_uart_send()`.

## Risks
The default receive parser assumes unframed NCI packets and a valid control-header payload length; drivers with extra framing need their own handling before calling into core receive paths. Close ordering is subtle: TX/RX skbs are freed, driver close runs, module references are dropped, and pending write work is canceled. Partial tty writes rely on later wakeups, so missing `write_wakeup` from a tty driver can stall TX. Incoming data before `nu->ndev` is attached is dropped.

## Test and Build Signals
Build signals are successful compilation of the line discipline and any registered NCI UART subdrivers. Runtime tests should cover line discipline registration/unregistration, `NCIUARTSETDRIVER`, send queue draining with partial tty writes, receive packet reconstruction across arbitrary byte chunking, and close during in-flight TX.
