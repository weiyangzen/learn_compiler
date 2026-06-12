# Research: sources/linux/drivers/bluetooth/hci_ath.c

## Purpose
`hci_ath.c` implements the Atheros ATH3K HCI UART protocol. It is essentially H4 with a transport-local power-management extension: before sending queued traffic, it may toggle modem control lines to wake an AR300x controller and tracks sleep-enable vendor commands to know when wakeup is required.

## Important APIs/data structures
- `struct ath_struct`: protocol-private state containing the parent `hci_uart`, current sleep flag, RX skb, TX queue, and a work item used for wakeup/send coordination.
- `struct ath_vendor_cmd`: packed format for ATH vendor command `0xfc0b`.
- `ath_wakeup_ar3k()`: manipulates `RTS` and reads `CTS` through tty modem-control callbacks to wake the controller.
- `ath_hci_uart_work()`: worker that performs wakeup if needed, then clears `HCI_UART_SENDING` and kicks the UART core transmit path.
- `ath_vendor_cmd()` / `ath_set_bdaddr()`: send ATH vendor command wrappers, currently used for BDADDR programming.
- Transport hooks:
  - `ath_open()`, `ath_close()`, `ath_flush()`
  - `ath_setup()`
  - `ath_recv()`
  - `ath_enqueue()`, `ath_dequeue()`

## Control flow
1. `ath_init()` registers the `ATH3K` HCI UART protocol.
2. `ath_open()` requires hardware flow control, allocates `ath_struct`, initializes the TX queue, and sets up the wakeup work item.
3. `ath_setup()` exposes `ath_set_bdaddr()` through `hdev->set_bdaddr`.
4. `ath_enqueue()` drops SCO traffic, inspects outgoing HCI commands for vendor opcode `HCI_OP_ATH_SLEEP` to update `cur_sleep`, prepends the one-byte packet type, queues the skb, marks the UART as sending, and schedules `ath_hci_uart_work()`.
5. `ath_hci_uart_work()` wakes the controller by toggling `RTS` if sleep is active and `CTS` is low. Once the controller is ready, it clears the send-in-progress bit and asks the HCI UART core to transmit queued data.
6. `ath_recv()` reassembles incoming ACL/SCO/event H4 frames and passes them to the HCI core.
7. `ath_close()` cancels work, frees queues/buffers, and releases protocol state.

## Dependencies
- HCI UART framework and generic H4 frame parsing.
- TTY modem-control operations (`tiocmget`, `tiocmset`) for wakeup sequencing.
- Bluetooth HCI sync command helper for vendor BDADDR writes.

## Integration points
- Registers an `HCI_UART_ATH3K` protocol with manufacturer ID `69`.
- Integrates with higher Bluetooth layers through the standard UART protocol callbacks only; no separate bus driver is present in this file.
- Sleep behavior is coordinated entirely through UART transport state and the vendor sleep-enable command observed in outbound traffic.

## Risks
- Wakeup depends on modem-control behavior from the underlying tty driver. Missing or incorrect `CTS`/`RTS` handling breaks transmit recovery.
- SCO packets are silently discarded in `ath_enqueue()`, so transports expecting SCO over this protocol would fail functionally.
- The sleep-state heuristic depends on sniffing one vendor command (`HCI_OP_ATH_SLEEP`); if firmware changes that contract, the wakeup logic may become stale.
- `ath_wakeup_ar3k()` uses timed sleeps and repeated modem toggles, which makes latency and race behavior hardware-sensitive.

## Test/build signals
- Build signal: protocol registration via `ath_init()` and `ath_deinit()`.
- Runtime success signals: queued TX resumes after worker wakeup, BDADDR writes succeed through vendor opcode `0xfc0b`, and `ath_recv()` passes reassembled H4 frames upward.
- Runtime failure signals: lack of flow control rejects `ath_open()`, frame reassembly errors are logged, and persistent low `CTS` prevents transmission progress.
