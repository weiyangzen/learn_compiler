# Research: sources/linux/net/rxrpc/io_thread.c

## Purpose

`io_thread.c` is the rxrpc local endpoint I/O and event loop. It receives UDP-encapsulated packets, parses and validates wire headers, demultiplexes packets to client or service connections and calls, processes error queue skbs, rejects bad packets, handles delayed receive injection, runs connection and call attend queues, connects new client calls, and shuts down the local endpoint thread.

## Important APIs and Data Structures

- `rxrpc_encap_rcv()` is the UDP encap receive hook that queues packets to `local->rx_queue`.
- `rxrpc_error_report()` transfers UDP error queue skbs to the local rx queue.
- `rxrpc_direct_abort()` and `rxrpc_direct_conn_abort()` mark skbs for reject ABORT generation.
- `rxrpc_io_thread()` is the kthread main loop for one `struct rxrpc_local`.
- Internal helpers include `rxrpc_input_version()`, `rxrpc_extract_header()`, `rxrpc_extract_abort()`, `rxrpc_input_packet()`, and `rxrpc_input_packet_on_conn()`.
- Key structures are `struct rxrpc_local`, `struct rxrpc_skb_priv`, `struct rxrpc_connection`, `struct rxrpc_channel`, `struct rxrpc_call`, and `struct sockaddr_rxrpc`.

## Control Flow

`rxrpc_encap_rcv()` runs from UDP receive context under RCU. It gets `local` from `sk_user_data`, stamps time if needed, marks the skb as a packet, optionally queues it to a delay-injection queue, and wakes the local I/O thread. `rxrpc_error_report()` similarly marks error skbs and wakes the thread.

The I/O thread repeatedly moves due delayed packets and the local rx queue into a private queue. For packet skbs it calls `rxrpc_input_packet()`, which strips the UDP header, extracts the RxRPC header and ACK metadata, validates packet type, call/sequence/service fields, handles VERSION requests, extracts peer address, and chooses client or service demux. Client-directed packets are looked up in `local->conn_ids`; service-directed packets first find a peer and then a service connection rbtree entry, or create a new incoming call if no connection exists.

`rxrpc_input_packet_on_conn()` validates security index and service ID/upgrade, updates highest serial, dispatches callNumber zero packets to `rxrpc_input_conn_packet()`, handles PMTU ACKs, locates the channel, discards old calls, retransmits cached terminal packets for previous calls, handles implicit service call termination, creates missing service calls, or queues the skb to the active call with `rxrpc_queue_rx_call_packet()`.

After packet distribution, the loop processes connection attend events, client connection reap timer flags, call attend events through `rxrpc_input_call_event()`, and new client calls through `rxrpc_connect_client_calls()`. It sleeps only when all queues and flags are empty, then on stop destroys the local endpoint and clears `local->io_thread`.

## Dependencies

The file depends on UDP encap hooks, skb queues, kthreads, RCU socket user data, peer lookup, connection lookup, service call acceptance, call and connection event handlers, output rejection, peer error/PMTUD handling, local endpoint destruction, tracepoints, optional loss and delay injection configs, and protocol header structures.

## Integration Points

This is the central runtime coordinator for the listed rxrpc files. `local_object.c` starts the kthread and installs the UDP hook. `call_object.c` and `conn_object.c` poke attend queues consumed here. `call_accept.c` creates incoming service calls from this path. `conn_client.c` assigns client channels when this loop sees new client calls. `input.c`, `conn_event.c`, `local_event.c`, and `peer_event.c` are all invoked from this demux loop.

## Risks

Header validation mistakes can either reject valid protocol traffic or pass malformed packets deeper into the stack. RCU lookup returns objects without refs, so `rxrpc_get_connection_maybe()` and `rxrpc_try_get_call()` must be used before queuing. Service implicit-end handling must not apply to client connections. Packet rejection relies on skb marks and priority; wrong marks generate wrong wire responses. The I/O loop is a serialization point, so blocking work must stay out of it. Shutdown must avoid leaving skbs queued after `io_thread` is cleared.

## Test and Build Signals

Signals include UDP packets reaching the I/O thread, VERSION replies, malformed packet rejection, client ACK/RESPONSE demux by IDR, service DATA demux by peer and service rbtree, incoming call creation for new service calls, terminal retransmission for duplicate old-call packets, error queue processing, delayed packet injection behavior, client call connection assignment, and clean kthread stop with local endpoint destruction.
