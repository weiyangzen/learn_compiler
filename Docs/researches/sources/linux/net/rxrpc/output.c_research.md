# Research: sources/linux/net/rxrpc/output.c

## Purpose
This file implements RxRPC packet transmission over UDP. It builds and sends ACK, DATA, ABORT, BUSY/reject, VERSION keepalive, path-MTU probe, and security RESPONSE packets, while updating transmission statistics, RTT probes, timers, and peer transmit marks.

## Important APIs and Data Structures
Important entry points include `do_udp_sendmsg()`, `rxrpc_send_ACK()`, `rxrpc_send_probe_for_pmtud()`, `rxrpc_send_abort_packet()`, `rxrpc_send_data_packet()`, `rxrpc_send_conn_abort()`, `rxrpc_reject_packet()`, `rxrpc_send_keepalive()`, and `rxrpc_send_response()`. Key structures include `struct rxrpc_wire_header`, `struct rxrpc_ackpacket`, `struct rxrpc_acktrailer`, `struct rxrpc_jumbo_header`, `struct rxrpc_send_data_req`, `struct rxrpc_txqueue`, and `struct rxrpc_txbuf`.

## Control Flow
ACK sending allocates local endpoint page-frag buffers, fills wire header, ACK bitmap, advertised receive window, MTU trailer, optional RTT probe state, then sends through UDP. DATA sending allocates a wire header, prepares one or more subpackets from the transmit queue, assigns serials, decides request-ACK reasons, records RACK/TLP metadata, chooses DF behavior, and handles UDP send results. Abort and reject helpers synthesize minimal wire packets. Response sending maps an skb to bvecs, writes the final serial into the header, and transmits. Keepalive uses VERSION packets to refresh peer/NAT state.

## Dependencies
The file depends on UDP/UDPv6 send functions, local endpoint socket state, peer PMTU data, connection serial allocation, call timers, congestion/RACK/TLP state, page-frag allocation, security-prepared tx buffers, skb scatter-gather helpers, and trace/stat counters.

## Integration Points
It is called by call event processing, sendmsg paths, security modules posting responses, peer keepalive worker, PMTU probing, and rejection logic from packet input. It writes fields defined in `protocol.h` and interacts closely with `peer_event.c`, `rtt.c`, and receive ACK processing.

## Risks
Header fields, serial allocation, and jumbo subpacket layout must stay consistent or peers will reject packets. ACK bitmap/window races can misrepresent receive state. `local->kvec` and page-frag buffers are shared local endpoint resources, so callers must respect expected serialization. MTU/DF decisions can trigger `-EMSGSIZE` and PMTU updates. Initial DATA send failures can complete calls locally.

## Test and Build Signals
Runtime signals include successful client/server DATA exchange, ACK and ACK trailer correctness, jumbo packet transmission counts, request-ACK reasons in stats/traces, retransmission behavior, ABORT propagation, response packet delivery during security handshakes, PMTU probe success/failure, and `/proc/net/rxrpc/stats` transmit counters.
