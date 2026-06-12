# Research: sources/linux/drivers/bluetooth/hci_h4.c

## Purpose
`hci_h4.c` implements the baseline H4 UART framing used by many Bluetooth controllers. It is the simplest transport in this group: it prepends one-byte packet types on transmit, reassembles typed HCI frames on receive, and registers itself as a generic HCI UART protocol.

## Important APIs/data structures
- `struct h4_struct` contains only `rx_skb` and a transmit queue `txq`.
- `h4_enqueue()` prepends the H4 packet-type byte and queues the skb.
- `h4_recv()` calls `h4_recv_buf()` using the standard H4 packet descriptor table for ACL, SCO, event, and ISO traffic.
- `h4_recv_buf()` is the reusable frame reassembly engine exported by this file; it handles packet type dispatch, fixed/variable header lengths, length extraction, alignment padding, and final callback invocation.
- `h4_dequeue()` pops the next transmit skb from `txq`.

## Control flow
- `h4_open()` allocates protocol-private state and initializes the TX queue.
- `h4_enqueue()` adds packet type and queues outbound traffic.
- `h4_recv()` feeds incoming bytes into `h4_recv_buf()`, which:
  - skips requested alignment padding,
  - allocates a new skb based on leading packet type,
  - accumulates header bytes until variable payload length can be derived,
  - validates tailroom and packet-type descriptors,
  - computes next padding requirement on frame completion,
  - dispatches the finished frame through the descriptor’s `recv` callback.
- `h4_flush()` and `h4_close()` purge queued outbound packets; close also frees partial RX state.

## Dependencies
- Bluetooth core HCI constants and `hci_recv_frame()`.
- Generic HCI UART protocol registration.
- Linux skb and unaligned-access helpers.

## Integration points
- Registers as `HCI_UART_H4` via `h4p`.
- `h4_recv_buf()` is exported and reused by other drivers in this subset, including Broadcom, Intel, TI HCILL, and Marvell.
- Works under the common `hci_ldisc.c` / HCI UART management layer.

## Risks
- The transport itself is simple, but `h4_recv_buf()` is shared infrastructure; bugs there affect multiple UART drivers.
- Variable-length parsing depends on correct `h4_recv_pkt` descriptors from callers; bad descriptors cause `-EILSEQ` or `-EMSGSIZE`.
- Padding/alignment support is subtle and stateful across calls.

## Test/build signals
- Build signals:
  - Exports `h4_recv_buf()` with `EXPORT_SYMBOL_GPL`.
  - Registers a minimal HCI UART protocol with no platform dependencies.
- Runtime signals:
  - “Frame reassembly failed” from callers typically reflects errors surfaced by `h4_recv_buf()`.
  - Successful parsing across ACL/SCO/event/ISO types validates both H4 and shared reassembly behavior.
