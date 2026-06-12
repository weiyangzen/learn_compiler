# Research: sources/linux/net/can/j1939/transport.c

## Purpose
Implements SAE J1939 simple, TP, and ETP transport for PF_CAN J1939 sockets. It segments outgoing payloads larger than a CAN frame, reassembles incoming multi-packet transfers, runs the RTS/CTS/DPO/EOMA/BAM/ABORT state machines, and reports TX/RX progress or aborts back to J1939 sockets through the error queue.

## Important APIs and Data Structures
The central state is `struct j1939_session`, keyed by `struct j1939_addr`, `tskey`, direction, timers, socket ownership, and `pkt` counters for total, acknowledged, transmitted, received, DPO, block, and last packet. Public entry points are `j1939_tp_send()`, `j1939_session_activate()`, `j1939_tp_recv()`, `j1939_simple_recv()`, `j1939_cancel_active_session()`, `j1939_tp_init()`, and reference helpers. Internal command constants model TP and ETP PGNs and control bytes.

## Control Flow
Transmit setup chooses `J1939_SIMPLE`, `J1939_TP`, or `J1939_ETP`, fixes address-claim derived addresses, creates a session, and schedules transmission. The TX timer drives RTS, DPO, data packets, and retries. Incoming control frames dispatch through `j1939_tp_cmd_recv()` to RTS, CTS, DPO, EOMA, or abort handlers; incoming data frames update session buffers and may schedule CTS/EOMA or complete reassembly. RX timers convert missing progress into protocol aborts or simple-send timeouts.

## Dependencies
Depends on `j1939-priv.h` for private socket, address-claim, send, receive, and error-queue helpers; on CAN skb extensions; on hrtimers, krefs, sk_buff queues, spinlocks, and netdev state.

## Integration Points
Called from the J1939 receive path for TP/ETP PGNs and from the J1939 socket send path for large payloads. It uses `j1939_send_one()` to inject CAN frames, `j1939_sk_recv()` to deliver completed messages, and `j1939_sk_queue_activate_next()` to advance per-socket pending queues.

## Risks
The code is timer and refcount heavy: missing a `j1939_session_put()`, skb reference release, or timer cancellation can leak or use after free. Session matching must distinguish reversed control traffic and local loopback. Packet bounds, PGN mismatches, broadcast ETP rejection, and retry limits are critical protocol-safety checks.

## Test/Build Signals
Built with the J1939 CAN module. Useful validation includes simple frame echo completion, TP unicast RTS/CTS/EOMA, BAM broadcast reassembly, ETP large payload transfer, abort reasons, netdev unregister cancellation, ENOBUFS retry behavior, and lockdep/KASAN runs around timer cancellation.
