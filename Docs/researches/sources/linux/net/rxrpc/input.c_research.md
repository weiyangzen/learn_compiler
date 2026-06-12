# Research: sources/linux/net/rxrpc/input.c

## Purpose

`input.c` processes packets after they have been assigned to a call. It handles DATA reception and SACK window management, jumbo splitting, ACK/ACKALL parsing, Tx window rotation, RTT sampling, congestion control, RACK/TLP integration, ABORT handling, phase transitions, and implicit service-call termination.

## Important APIs and Data Structures

- `rxrpc_congestion_degrade()` reduces the congestion window after idle transmission periods.
- `rxrpc_input_call_packet()` dispatches call-bound DATA, ACK, BUSY, ABORT, and ACKALL packets.
- `rxrpc_implicit_end_call()` handles a new service call implicitly ending the previous call on a channel.
- Internal key helpers include `rxrpc_congestion_management()`, `rxrpc_rotate_tx_window()`, `rxrpc_end_tx_phase()`, `rxrpc_receiving_reply()`, `rxrpc_end_rx_phase()`, `rxrpc_input_data_one()`, `rxrpc_input_split_jumbo()`, `rxrpc_input_ack()`, and `rxrpc_input_soft_acks()`.
- Important state is in `struct rxrpc_call`: Tx queues, `acks_*` fields, receive SACK window/table, receive queues, RTT cache, congestion fields, RACK/TLP fields, timers, and call flags.
- `struct rxrpc_ack_summary` carries per-ACK effects into congestion and RACK/TLP logic.

## Control Flow

For DATA, `rxrpc_input_call_packet()` updates receive serial and receive timeout, then calls `rxrpc_input_data()`. Client calls receiving reply DATA first implicitly hard-ACK all request DATA through `rxrpc_receiving_reply()`. Service calls refresh request idle timeout. `rxrpc_input_split_jumbo()` clones jumbo subpackets as needed and feeds each to `rxrpc_input_data_one()`, which validates last-packet consistency, window bounds, duplicates, out-of-sequence placement, SACK table bits, and ACK priority. In-order packets move to `recvmsg_queue`; out-of-order packets go to `rx_oos_queue` until holes are filled. Terminal DATA triggers receive-phase end and delayed terminal ACK/completion or server request ACK state.

For ACK, `rxrpc_input_ack()` parses hard ACK, previous packet, ACK reason, ACKed serial, optional trailer, and soft ACK array. It rejects regressing ACKs, handles NAT-reset heuristics, updates RTT probes, adjusts peer MTU/window information from trailers, validates the ACK range, rotates hard-ACKed Tx buffers with `rxrpc_rotate_tx_window()`, applies soft ACK/NAK bitmaps per txqueue segment, and then runs congestion management, RACK loss detection, and TLP ACK processing. PING ACKs generate PING_RESPONSE; requested ACKs generate ACK_REQUESTED responses.

`rxrpc_rotate_tx_window()` frees hard-ACKed txbufs, records RTT samples, updates ACK/SACK counters, clears lost/retransmitted bits, advances `tx_bottom`, frees empty txqueue segments, and detects when the last packet has been fully ACKed. ACKALL rotates through `tx_top`. ABORT completes the call remotely aborted.

## Dependencies

The file depends on skb manipulation, rxrpc output ACK helpers, txbuf refcounting, RTT calculation, RACK/TLP helpers from `input_rack.c`, call completion from `call_state.c`, recvmsg notification, peer PMTU state, rxrpc statistics, tracepoints, sequence comparison helpers, and call timers/events from `call_event.c`.

## Integration Points

`call_event.c` calls `rxrpc_input_call_packet()` while draining a call's rx queue. `io_thread.c` queues packets to calls after connection/channel demux. Output paths consume updated Tx window, congestion, RTT, PMTU, and jumbo settings. `recvmsg.c` consumes `recvmsg_queue` and synchronizes with receive-phase transitions. `input_rack.c` receives ACK summaries and txqueue ACK bitmaps from this file.

## Risks

ACK validation, Tx rotation, and SACK bitmap extraction are high-risk areas. Off-by-one errors around `firstPacket`, `hard_ack`, `tx_bottom`, `tx_top`, and txqueue boundaries can free live txbufs or miss completions. Jumbo splitting mutates skb-private header fields while cloning subpackets. Receive SACK table indexes wrap modulo `RXRPC_SACK_SIZE`. Congestion and RACK counters must stay consistent when ACKs flip between ACK and NAK. NAT-reset heuristics abort calls on specific ACK patterns and must not trigger on valid traffic.

## Test and Build Signals

Signals include correct in-order and out-of-order DATA delivery, duplicate and exceeds-window ACK generation, jumbo packet handling, terminal DATA completing client receive or moving server request to ACK state, ACKALL handling, remote ABORT reporting, Tx buffer freeing after hard ACKs, soft ACK/NAK retransmission, RTT sample updates, congestion window growth/reduction, RACK/TLP trace events, and no counter underflows under loss/reordering injection.
