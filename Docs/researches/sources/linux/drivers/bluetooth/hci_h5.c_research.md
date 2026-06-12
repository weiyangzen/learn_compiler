# Research: sources/linux/drivers/bluetooth/hci_h5.c

## Purpose
`hci_h5.c` implements the H5 three-wire UART transport, including the H5 link-establishment handshake, reliable/unreliable packet queues, SLIP framing with optional CRC, sleep/wakeup coordination, and vendor extensions for Realtek serdev devices.

## Important APIs/data structures
- `struct h5` holds the full protocol state: `unack`/`rel`/`unrel` queues, RX state machine fields, retransmission timer, sequence/ack/window tracking, protocol state (`UNINITIALIZED`, `INITIALIZED`, `ACTIVE`), sleep state, vendor hooks, and optional wake GPIOs.
- `struct h5_vnd` abstracts vendor-specific lifecycle hooks (`setup`, `open`, `close`, `suspend`, `resume`) and private-state sizing.
- `h5_timed_event()` drives handshake retries while inactive and retransmission while active.
- `h5_handle_internal_rx()` processes H5 link packets such as sync, conf, wake, woken, and sleep requests.
- `h5_prepare_pkt()` builds escaped H5 frames with sequence, ack, checksum, and optional CRC.
- `h5_dequeue()` coordinates wakeup requests, prioritizes unreliable traffic, enforces transmit window limits, and emits standalone ACK packets when required.

## Control flow
- Open path:
  - `h5_open()` obtains or allocates `struct h5`, initializes queues and RX state, starts the timer, sets the default window, invokes vendor `open`, marks init pending, and schedules the first handshake retry.
- Handshake path:
  - `h5_timed_event()` keeps sending sync/conf packets until the state reaches `H5_ACTIVE`.
  - `h5_handle_internal_rx()` responds to sync/conf exchanges, transitions to `H5_ACTIVE`, and calls `hci_uart_init_ready()` when initialization completes.
- RX path:
  - `h5_recv()` is a byte-stream parser using `rx_func` callbacks.
  - `h5_rx_3wire_hdr()` validates header checksum, ordering, and active-state constraints.
  - `h5_rx_payload()` branches to CRC verification or immediate completion.
  - `h5_complete_rx_pkt()` updates ACK state, culls acknowledged packets, delivers HCI event/ACL/SCO/ISO frames, or routes internal link packets.
- TX path:
  - `h5_enqueue()` validates packet size/type and classifies packets as reliable or unreliable.
  - `h5_dequeue()` may first force a wakeup exchange, then packages queued packets through `h5_prepare_pkt()`.
- Vendor path:
  - Serdev probe uses ACPI/OF match data to select vendor behavior.
  - Realtek hooks (`h5_btrtl_*`) perform GPIO reset sequencing, UART parameter setup, firmware download via `btrtl`, and suspend/resume workarounds including reprobe on resume for power-losing devices.

## Dependencies
- Bluetooth core plus generic HCI UART core.
- CRC and bit-reversal helpers for H5 CRC.
- Serdev, PM runtime, GPIO, ACPI, OF, and Realtek `btrtl` helpers for vendor devices.

## Integration points
- Registers protocol `HCI_UART_3WIRE`.
- Registers serdev driver `hci_uart_h5`.
- Calls `hci_uart_init_ready()` after the H5 handshake instead of immediate HCI registration.
- Realtek integration uses `btrtl_initialize`, `btrtl_get_uart_settings`, `btrtl_download_firmware`, and quirk propagation.

## Risks
- The transport has multiple interacting state machines: handshake, sleep/wakeup, retransmission, and RX parsing; race conditions here are easy to introduce.
- Sequence/ACK validation drops out-of-order reliable packets immediately, which is correct but sensitive to parser bugs.
- Runtime-PM and GPIO wake logic differ by vendor; Realtek devices may require reprobe after resume because state is lost.
- Queue/timer behavior is central: incorrect timer handling can stall initialization or create endless retransmissions.
- The file accepts vendor-specific private allocations and hooks, so misuse of `sizeof_priv` or lifecycle ordering would corrupt state.

## Test/build signals
- Build signals:
  - Optional Realtek vendor support behind `CONFIG_BT_HCIUART_RTL`.
  - ACPI and OF match tables for multiple Realtek parts.
- Runtime signals:
  - Successful sync/conf exchange followed by `Three-wire init complete` and `hci_uart_init_ready()` indicates the protocol is live.
  - Retransmission logs, CRC failures, and “Non-link packet received in non-active state” are important negative signals.
  - Realtek bring-up depends on successful baud-rate command, firmware download, and post-download reset timing.
