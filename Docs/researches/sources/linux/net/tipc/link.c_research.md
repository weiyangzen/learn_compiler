# Research: sources/linux/net/tipc/link.c

## Purpose
`link.c` implements the core TIPC link protocol: link creation, finite-state machine, continuity supervision, sliding-window transmit, receive ordering and reassembly, broadcast receiver/sender coordination, retransmission, failover/synchronization tunneling, congestion wakeups, link statistics, and netlink reporting.

## Important APIs/data structures
- `struct tipc_link` is the central state object. It stores peer identity, session and bearer IDs, FSM state, capabilities, supervision counters, monitor state, MTU, transmit/backlog/defer/wakeup queues, send and receive sequence numbers, congestion window, reassembly buffers, failover queues, broadcast link references, ACK/NACK state, and statistics.
- `struct tipc_stats` tracks packet, state/probe/NACK, bundle/fragment, retransmit, congestion, duplicate, and profiling counters.
- Link FSM events and states are declared in `link.h` and implemented by `tipc_link_fsm_evt()`.
- Creation APIs are `tipc_link_create()` for unicast links and `tipc_link_bc_create()` for broadcast send/receive links.
- Data-plane APIs include `tipc_link_xmit()`, `tipc_link_rcv()`, `tipc_link_timeout()`, `tipc_link_build_state_msg()`, `tipc_link_build_reset_msg()`, and broadcast ACK/NACK helpers.
- Management APIs include MTU/window/tolerance/priority setters, state accessors, netlink dump functions, and diagnostics through `tipc_link_dump()`.

## Control flow
Creation initializes queues, names, MTU/window parameters, bearer identity, peer caps, and starting state. Reset purges queues, releases reassembly/failover buffers, resets sequence numbers and monitor state, and wakes congested users by moving wakeup messages to the input queue.

Transmit through `tipc_link_xmit()` checks message size and backlog limits, assigns sequence/ACK fields while the transmit queue is inside the congestion window, clones skbs to the caller's xmit queue, and queues originals in `transmq` for retransmission until ACKed. If the window is full, it bundles where possible or places skbs in `backlogq`. ACK processing through `tipc_link_advance_transmq()` releases acknowledged skbs, retransmits gaps, handles gap-ACK blocks, detects repeated retransmission failure, advances backlog, and prepares user wakeups.

Receive through `tipc_link_rcv()` routes protocol messages to `tipc_link_proto_rcv()`. Data packets reset silence counters, validate link up state and sequence window, ACK local transmit packets, sort out-of-order packets into `deferdq`, request NACKs for gaps, deliver in-order payloads, and periodically sends state ACKs. Payload delivery uses `tipc_data_input()` for direct delivery, multicast/group/name-distributor routing, and crypto messages; bundler, fragmenter, tunnel, and broadcast protocol users are further processed by `tipc_link_input()` or tunnel-specific handling.

Protocol receive processes `RESET_MSG`, `ACTIVATE_MSG`, and `STATE_MSG`. Reset/activate negotiate MTU, interface name, session, tolerance, priority, and FSM transitions. State messages validate optional gap-ACK blocks, update monitor domains, reply to probes, request NACKs when peer send state indicates missing packets, process ACK/gap data, update congestion window, and advance backlog.

Broadcast paths maintain a namespace-global send link and per-peer receive links. Initial broadcast sync establishes per-peer receive sequence. Later state, ACK, gap, and compatibility NACK messages coordinate retransmission without flooding. Failover/synch paths wrap outstanding transmit/backlog packets into `TUNNEL_PROTOCOL` messages and restore ordered delivery through `drop_point` and failover defer queues.

## Dependencies
The file depends on TIPC core, subscription, broadcast, socket, name distribution, discovery, netlink, monitor, trace, crypto, and packet scheduler headers. It uses kernel sk_buff queues, timers through callers, netlink attributes, generic netlink, tracing, and packet priority constants.

## Integration points
- Node management owns links, calls FSM, timeout, failover, receive, and transmit APIs, and interprets returned `TIPC_LINK_*` events.
- Bearer paths transmit xmit queues produced by link operations.
- Broadcast code calls broadcast add/remove/sync/ACK/NACK helpers under `tipc_bcast_lock()`.
- Monitor domains are piggybacked in `LINK_PROTOCOL/STATE_MSG` through `tipc_mon_prep()` and `tipc_mon_rcv()`.
- Crypto affects `tipc_link_mss()` and decrypted `MSG_CRYPTO` handling.
- Netlink management and diagnostics call link netlink add and dump functions.

## Risks
- Link FSM legality is explicit; missing an event transition can leave links stuck in reset, establishing, synching, or failover states.
- Sequence arithmetic uses 16-bit wrapping helpers. Bugs in `less()`, ACK/gap handling, or queue sorting can release unacked packets or retransmit incorrectly.
- Original skbs in `transmq` and clones in xmit queues have different ownership. Error paths must avoid freeing the wrong copy.
- Congestion wakeups are pseudo messages on `inputq`; backlog counter drift can leave senders asleep or overrun link queues.
- Broadcast gap-ACK state is complex and stores copied `last_ga` blocks per receiver; malformed gap blocks are ignored or warned, but state corruption can cause retransmission storms.
- Failover tunneling has MTU-sensitive behavior and compatibility modes. Queue handoff between failed link and tunnel link must preserve ordering and reassembly state.
- `tipc_data_input()` accepts `MSG_CRYPTO` only after decrypt marking; bypassing that check would expose key distribution handling to plaintext packets.

## Test/build signals
- Build should cover crypto-enabled and crypto-disabled `tipc_link_mss()` paths, netlink stats, and tracing.
- Runtime tests should include RESET/ACTIVATE handshakes, session mismatch, peer stopping, tolerance/priority negotiation, ordered and out-of-order data, duplicate drops, bundling, fragmentation/reassembly, retransmission with gap ACK blocks, congestion/backlog wakeups, broadcast initial sync, broadcast NACK compatibility, failover and enhanced tunnel fragmentation, and monitor piggyback data.
- Netlink tests should validate link stats/properties and broadcast link output, including message-size failure paths.
