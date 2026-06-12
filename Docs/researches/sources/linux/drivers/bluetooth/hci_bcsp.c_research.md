# Research: sources/linux/drivers/bluetooth/hci_bcsp.c

## Purpose
`hci_bcsp.c` implements the legacy BCSP three-wire UART transport used by some Bluetooth chipsets. It adds a reliable/unreliable channel model, SLIP framing, optional CRC, sequencing/acknowledgement, retransmission timer handling, and limited BCSP link-establishment packet support on top of raw HCI payload transport.

## Important APIs/data structures
- `struct bcsp_struct` holds the protocol state: reliable/unreliable/unacked queues, receive state machine, CRC state, sequence numbers, pending ACK flag, retransmission timer, and parent `hci_uart`.
- `bcsp_prepare_pkt()` builds a BCSP frame: chooses BCSP channel, fills header with seq/ack/CRC bits, escapes bytes with SLIP encoding, and appends optional CRC.
- `bcsp_dequeue()` prioritizes unreliable packets, then reliable packets within `BCSP_TXWINSIZE`, and finally sends empty ACK packets when needed.
- `bcsp_pkt_cull()` removes acked reliable packets from `unack`.
- `bcsp_recv()` is the byte-oriented receive state machine across delimiter, header, payload, and CRC states.
- `bcsp_complete_rx_pkt()` validates sequencing, updates ACK state, routes payloads to HCI ACL/event/SCO or BCSP link-establishment handling, and synthesizes vendor events when `hciextn` is enabled.

## Control flow
- Open path:
  - `bcsp_open()` allocates the protocol state, initializes queues/timer, sets initial RX state, and enables CRC according to module parameter `txcrc`.
- TX path:
  - `bcsp_enqueue()` classifies outgoing HCI packets into reliable (`ACL`, `COMMAND`) or unreliable (`SCO`) queues.
  - `bcsp_dequeue()` packages the next eligible frame and moves reliable packets into `unack`, arming the retransmission timer.
- RX path:
  - `bcsp_recv()` consumes one byte at a time, handles SLIP unescaping, verifies header checksum, optionally verifies CRC, and invokes `bcsp_complete_rx_pkt()`.
  - `bcsp_handle_le_pkt()` replies to BCSP link-establishment “conf” packets and logs “sync” packets as device-reset evidence.
- Recovery path:
  - `bcsp_timed_event()` fires when unacked packets time out; it rewinds the transmit sequence number and moves all `unack` packets back to `rel` for retransmission.
- Close path:
  - `bcsp_close()` synchronously shuts down the timer, purges all queues, frees receive buffers, and releases state.

## Dependencies
- Generic HCI UART core through `struct hci_uart_proto`.
- Bluetooth core HCI helpers for frame injection and packet typing.
- Linux skb, timer, bit-reversal, and unaligned-access helpers.

## Integration points
- Registers as protocol `HCI_UART_BCSP` via `bcsp_init()` / `bcsp_deinit()`.
- Depends on `hci_ldisc.c` or serdev-facing HCI UART infrastructure to provide lifecycle and byte-stream transport.
- Module parameters:
  - `txcrc` controls whether outbound BCSP packets include CRC.
  - `hciextn` allows vendor-extension channels to be converted to HCI vendor events.

## Risks
- Receive parsing is byte-stream stateful and fragile around malformed delimiters/escape sequences; errors reset packet assembly.
- Reliable delivery depends on correct window/sequence tracking; out-of-order frames are dropped and only partially tolerated.
- Retransmission rewinds `msgq_txseq`; bugs here would desynchronize peer acknowledgements.
- `hciextn` path rewraps unknown BCSP channels as vendor events, which may hide protocol mismatches.
- `bcsp_flush()` is effectively a no-op, so cleanup depends on close-path purges and generic HCI UART handling.

## Test/build signals
- Build signals:
  - Exposes module parameters for CRC and extension behavior.
  - Registers a standalone HCI UART protocol with no platform-binding logic.
- Runtime signals:
  - Logs such as “Checksum failed”, “Out-of-order packet arrived”, and “Peer acked invalid packet” are central diagnostics.
  - Successful conf/conf-rsp exchange and steady `unack` draining indicate a healthy BCSP session.
