# Research: sources/linux/net/rxrpc/peer_event.c

## Purpose
This file handles peer-related asynchronous events: UDP error-queue/ICMP reports, path-MTU adjustment, distribution of network/local errors to affected calls, peer keepalive scheduling, and PMTU probe feedback.

## Important APIs and Data Structures
Important functions include `rxrpc_input_error()`, `rxrpc_input_probe_for_pmtud()`, and `rxrpc_peer_keepalive_worker()`. Internal helpers include `rxrpc_lookup_peer_local_rcu()`, `rxrpc_adjust_mtu()`, `rxrpc_store_error()`, `rxrpc_distribute_error()`, `rxrpc_peer_get_tx_mark()`, and `rxrpc_peer_keepalive_dispatch()`. Key data lives in `struct rxrpc_peer`: MTU/probe fields, `error_targets`, last transmit time, and keepalive list linkage.

## Control Flow
UDP error reports are mapped back to a `sockaddr_rxrpc`, looked up under RCU, and either used to reduce PMTU for fragmentation errors or stored/distributed as call completion errors. Distribution drains `peer->error_targets`, completes each call, and pokes call event processing. Keepalive work collects newly added or expired peers, optionally sends VERSION keepalive packets, then re-buckets peers according to last transmission time. PMTU probe responses update good/bad/trial bounds and schedule further probes when needed.

## Dependencies
This file depends on Linux extended error queue metadata, ICMP/ICMPv6 constants, peer lookup from `peer_object.c`, output keepalive sending, call completion/event logic, namespace timers, and RxRPC PMTU tracepoints.

## Integration Points
The local UDP socket error callback feeds `rxrpc_input_error()`. The output path calls `rxrpc_input_probe_for_pmtud()` when MTU probe sends fail or ACKs indicate probe progress. Peer keepalive is driven by namespace timers initialized in `net_ns.c` and sends packets through `output.c`.

## Risks
Incorrect address reconstruction from error skbs can assign errors to the wrong peer. PMTU reductions must not go below protocol header requirements. Error fanout removes calls from `error_targets`, so locking must prevent list corruption while completion callbacks run. Keepalive timer rearming during namespace teardown is guarded by `rxnet->live`.

## Test and Build Signals
Signals include ICMP fragmentation-needed reducing `peer->max_data`, network errors completing waiting calls, VERSION keepalive packets after inactivity, peer keepalive timer rearming only when live, PMTU probe traces showing good/bad convergence, and `/proc/net/rxrpc/peers` reflecting MTU, RTT, RTO, and last-use changes.
