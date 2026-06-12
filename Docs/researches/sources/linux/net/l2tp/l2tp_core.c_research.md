# Research: sources/linux/net/l2tp/l2tp_core.c

## Purpose

`l2tp_core.c` implements the L2TP data-plane and lifetime core. It manages per-network-namespace tunnel and session indexes, reference counting, asynchronous deletion, UDP/IP tunnel socket setup, receive sequencing/reordering, L2TP header construction, transmit over tunnel sockets, and exported APIs used by L2TP netlink, PPP, ethernet, and IP encapsulation modules.

## Important APIs and Data Structures

- `struct l2tp_net` holds per-net tunnel IDR, L2TPv2 session IDR, L2TPv3 session IDR, and a collision hash for UDP L2TPv3 sessions with duplicate session IDs.
- `struct l2tp_skb_cb` overlays part of `skb->cb` to track receive sequence state, payload length, and reorder expiry.
- Lookup APIs: `l2tp_tunnel_get()`, `l2tp_tunnel_get_next()`, `l2tp_v2_session_get()`, `l2tp_v3_session_get()`, `l2tp_session_get()`, `l2tp_session_get_next()`, and `l2tp_session_get_by_ifname()`.
- Lifetime APIs: `l2tp_tunnel_create()`, `l2tp_tunnel_register()`, `l2tp_tunnel_delete()`, `l2tp_session_create()`, `l2tp_session_register()`, and `l2tp_session_delete()`.
- Data path APIs: `l2tp_udp_encap_recv()`, `l2tp_recv_common()`, `l2tp_session_set_header_len()`, and `l2tp_xmit_skb()`.
- Socket integration helpers include `l2tp_tunnel_sock_create()`, `l2tp_validate_socket()`, `l2tp_udp_encap_destroy()`, and `l2tp_sk_to_tunnel()`.

## Control Flow

Module init registers per-net state and creates an unbound workqueue. Each namespace initializes the tunnel and session IDRs. On namespace pre-exit, all tunnels are scheduled for deletion and the workqueue is flushed twice so tunnel deletion can enqueue session deletion and then process those sessions.

Tunnel creation allocates and initializes an unregistered `struct l2tp_tunnel`. Registration reserves the tunnel ID in the per-net IDR, obtains either a userspace-provided socket or a kernel-created UDP/IP socket, validates family/protocol/namespace/busy state, installs UDP encapsulation callbacks for UDP tunnels, stores the socket reference, and publishes the tunnel in the IDR. Tunnel deletion is idempotent and queues work that closes sessions, releases kernel-created sockets, removes the tunnel from the IDR, and drops references.

Session creation initializes sequence state, reorder queue, collision keys, callbacks work, configuration fields, cookies, L2-specific sublayer type, and header length. Registration locks the tunnel and per-net session IDR, rejects new sessions if the tunnel is closing, inserts L2TPv2 sessions by `(tunnel_id, session_id)` key, and inserts L2TPv3 sessions by session ID. UDP L2TPv3 duplicate session IDs are supported through a collision list and hash keyed by tunnel socket plus session ID. Session deletion removes lookup entries, purges reorder queues, calls pseudowire close callbacks, and drops references.

UDP receive starts in `l2tp_udp_encap_recv()`. It strips the UDP header, rejects short packets, parses L2TPv2 or L2TPv3 identifiers, passes control packets to userspace, looks up a session for data packets, verifies version and optional L2TPv3 cookie/sublayer linearity, then calls `l2tp_recv_common()`. Common receive validates cookies, parses sequence numbers, adapts LAC sequence sending under LNS control, handles optional L2TPv2 offset, queues packets for reordering, discards stale or out-of-window packets, updates stats, and invokes the pseudowire `recv_skb` callback.

Transmit starts with a pseudowire calling `l2tp_xmit_skb()`. The core ensures enough headroom, pushes L2TPv2 or L2TPv3 headers, optionally pushes UDP headers and checksums, serializes with the tunnel socket lock, validates userspace-provided socket state, sends via IPv4 or IPv6 IP output, and updates tunnel/session stats.

## Dependencies

The core depends on IDR, RCU lists, refcounts, workqueues, SKBs, UDP tunnel helpers, IPv4/IPv6 output helpers, namespace infrastructure, XFRM route/policy headers, netfilter connection tracking reset, and Linux L2TP UAPI definitions. IPv6 transmit and socket creation paths are conditional on `CONFIG_IPV6`.

## Integration Points

`l2tp_netlink.c` calls tunnel/session creation, registration, deletion, lookup, stats, and XFRM-detection APIs. `l2tp_eth.c` creates sessions with pseudowire callbacks and transmits packets through `l2tp_xmit_skb()`. `l2tp_ip.c` and `l2tp_ip6.c` deliver plain IP L2TPv3 data to `l2tp_recv_common()` and use `l2tp_sk_to_tunnel()` on socket destruction. Debugfs walks tunnels and sessions through the exported lookup iteration APIs.

## Risks

The highest-risk areas are concurrent deletion and lockless RX lookup. IDR entries, RCU lists, refcount increments, collision lists, and asynchronous workqueue teardown must stay in sync. L2TPv3 collision behavior intentionally differs between UDP and IP encapsulation for existing userspace compatibility. Receive parsing is sensitive to packet linearity and header offsets; a missed `pskb_may_pull()` would risk invalid memory access. Transmit uses nested socket locking because L2TP may encapsulate traffic from one userspace socket through another, so lockdep subclassing must be preserved. Namespace exit depends on workqueue flushing to avoid leftover IDR entries.

## Test and Build Signals

Build signals include successful core compilation with IPv6 enabled and disabled. Runtime signals include tunnel/session create/delete through netlink, duplicate L2TPv3 UDP session ID handling, UDP data/control demultiplexing, plain IP tunnel socket creation, sequence reordering and discard counters, clean namespace teardown without IDR warnings, correct stats increments, and no refcount/RCU warnings under concurrent RX, TX, and deletion.
