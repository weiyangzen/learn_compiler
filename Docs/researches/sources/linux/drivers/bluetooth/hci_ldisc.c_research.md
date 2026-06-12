# Research: sources/linux/drivers/bluetooth/hci_ldisc.c

## Purpose
`hci_ldisc.c` is the generic Bluetooth HCI UART line-discipline core. It provides protocol registration, TTY line-discipline lifecycle, HCI device registration, protocol selection ioctls, transmit work scheduling, receive dispatch, flow-control toggling, baud-rate helpers, and module init/exit that wires in all supported UART subprotocols.

## Important APIs/data structures
- `hup[]` stores registered `struct hci_uart_proto` implementations by protocol ID.
- `hci_uart_register_proto()` / `hci_uart_unregister_proto()` manage that registry.
- `hci_uart_tx_wakeup()` schedules `write_work` safely from normal or IRQ contexts.
- `hci_uart_write_work()` drains protocol-provided skbs into the underlying tty write op, preserves partially written skbs, and updates HCI stats.
- `hci_uart_register_dev()` allocates and initializes `hci_dev`, calls protocol `open()`, and registers the HCI device unless init is deferred.
- `hci_uart_setup()` applies init/oper speeds, optional protocol-specific `set_baudrate()` / `setup()`, and fallback vendor detection via `READ_LOCAL_VERSION`.
- `hci_uart_tty_ioctl()` handles `HCIUARTSETPROTO`, `GETPROTO`, `GETDEVICE`, and flag-setting ioctls.

## Control flow
- Module init:
  - `hci_uart_init()` registers line discipline `N_HCI` and then conditionally initializes all compiled-in UART subprotocol modules.
- TTY open path:
  - `hci_uart_tty_open()` checks capability and write support, allocates `struct hci_uart`, initializes locks/work items/default alignment/speed, and attaches it to `tty->disc_data`.
- Protocol selection path:
  - Userspace issues `HCIUARTSETPROTO`; `hci_uart_set_proto()` looks up the protocol, then `hci_uart_register_dev()` allocates `hci_dev`, calls protocol `open()`, marks `PROTO_INIT`, and either registers immediately or waits for deferred init.
  - On success it marks `PROTO_READY` and clears `PROTO_INIT`.
- Data path:
  - `hci_uart_send_frame()` hands outgoing skbs to protocol `enqueue()` and triggers transmit work.
  - `hci_uart_write_work()` repeatedly calls protocol `dequeue()`, writes bytes to tty, and frees completed skbs.
  - `hci_uart_tty_receive()` forwards raw bytes to protocol `recv()` while accounting RX stats.
- Close path:
  - `hci_uart_tty_close()` cancels init/write work, clears `PROTO_READY`, closes and flushes the HCI device, unregisters/frees `hci_dev` when present, calls protocol `close()`, and frees the UART object.
- Module exit:
  - `hci_uart_exit()` deinitializes compiled-in protocols in reverse and unregisters the line discipline.

## Dependencies
- TTY line-discipline APIs, workqueues, rwsems, and tty modem-control ops.
- Bluetooth core HCI device allocation/registration and synchronous HCI command helpers.
- Vendor helpers `btintel` and `btbcm` for optional fallback vendor detection.
- Compiled-in protocol modules such as H4, BCSP, LL, H5, Intel, BCM, and MRVL.

## Integration points
- Central integration layer for all UART protocols in this subset.
- Exposes helper APIs used by transport drivers:
  - `hci_uart_tx_wakeup`
  - `hci_uart_set_flow_control`
  - `hci_uart_set_speeds`
  - `hci_uart_set_baudrate`
  - `hci_uart_init_ready`
  - `hci_uart_wait_until_sent`
- Registers line discipline alias `N_HCI`.

## Risks
- Lifecycle ordering is subtle: protocol timers/workqueues may race with TTY close, so the file relies on careful flag clearing plus `cancel_work_sync()`.
- Partial tty writes require preserving `tx_skb`; mistakes here cause packet truncation or double-free.
- Protocol callbacks run under shared state and mixed contexts; flag misuse can expose use-after-free races during close or deferred init.
- Flow-control manipulation differs between serdev and tty paths and directly toggles RTS/CRTSCTS, so platform UART quirks can surface here.
- Fallback vendor detection is opportunistic and only safe when manufacturer data is trustworthy.

## Test/build signals
- Build signals:
  - `module_init` registers `n_hci` and conditionally pulls in each compiled protocol.
  - Module metadata includes `MODULE_ALIAS_LDISC(N_HCI)`.
- Runtime signals:
  - Successful `HCIUARTSETPROTO` followed by HCI device registration is the primary bring-up indicator.
  - Close-path stability is important; this file contains explicit comments about preventing requeue/double-free races.
  - Protocol-specific failures usually surface through this layer as `-EUNATCH`, registration failure, or recv/write-work errors.
