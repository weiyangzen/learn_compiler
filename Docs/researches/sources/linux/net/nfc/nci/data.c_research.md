# Research: sources/linux/net/nfc/nci/data.c

## Purpose

`data.c` implements NCI data packet transmission and reception. It completes upper-layer data exchanges, computes connection payload limits, fragments outbound data according to connection MTU/credits, and reassembles inbound fragments before callback delivery.

## Important APIs and Data Structures

- `nci_data_exchange_complete()` invokes the active data exchange callback and clears callback state.
- `nci_conn_max_data_pkt_payload_size()` returns the maximum payload for a connection ID.
- `nci_send_data()` queues data for transmission on a connection.
- `nci_rx_data_packet()` handles inbound NCI data packets.
- Internal helpers include `nci_push_data_hdr()`, `nci_queue_tx_data_frags()`, and `nci_add_rx_data_frag()`.

## Control Flow

Transmit validates connection state and fragments an skb into NCI data packets with data headers. Each fragment is queued to the device transmit queue for `nci_tx_work()` in `core.c`, which handles sending and credit accounting. Receive parses the data header, appends fragments to `ndev->rx_data_reassembly` when the packet boundary flag indicates continuation, and completes only when the final fragment arrives.

## Dependencies

The file depends on NCI core structures, connection info from the NCI device, sk_buff allocation/copying, packet-boundary flags, connection credits, and callback state owned by `core.c`.

## Integration Points

`core.c` calls `nci_rx_data_packet()` from RX dispatch and uses queued data fragments in its TX worker. NFC operation paths such as transceive and target-mode send call `nci_send_data()` indirectly or directly to move payloads over static or dynamic NCI connections. HCI support uses NCI logical connections as well.

## Risks

Fragmentation must preserve skb ownership and correctly copy headroom/tailroom. Credit exhaustion or incorrect connection lookup can stall data exchange. Reassembly state is global to the NCI device, so interleaved fragmented streams need careful connection assumptions. Callback completion must occur exactly once, including error paths.

## Test and Build Signals

Signals include payload-size queries for RF and dynamic connections, outbound fragmentation at MTU boundaries, tx queue growth with correct headers, inbound fragmented and unfragmented completion, data callback invocation with errors, and no leaked `rx_data_reassembly` buffers.
