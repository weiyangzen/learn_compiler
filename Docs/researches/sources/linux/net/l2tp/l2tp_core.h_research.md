# Research: sources/linux/net/l2tp/l2tp_core.h

## Purpose

`l2tp_core.h` is the internal interface contract shared by L2TP core, protocol encapsulation modules, netlink management, debugfs, and pseudowire drivers. It defines tunnel/session state, configuration structures, statistics, callback contracts, exported core APIs, and small helpers for header sizing, MTU lookup, XFRM detection, and L2TPv3 option linearization.

## Important APIs and Data Structures

- `struct l2tp_stats` stores atomic transmit, receive, error, sequencing, cookie, out-of-sequence, and invalid packet counters.
- `struct l2tp_session_cfg` carries netlink/user configuration for pseudowire type, sequence behavior, LNS/LAC mode, cookies, L2-specific sublayer, reorder timeout, and interface name.
- `struct l2tp_session` is the pseudowire instance. It tracks IDs, cookies, sequence numbers, reorder queue, per-tunnel and per-net linkage, refcounting, stats, deletion work, callbacks, and pseudowire-private storage.
- `struct l2tp_tunnel_cfg` stores encapsulation type and optional kernel-created socket addressing for IPv4/IPv6 UDP or IP encapsulation.
- `struct l2tp_tunnel` tracks tunnel identity, version, encapsulation, socket, namespace, session list, stats, refcount, and deletion work.
- `struct l2tp_nl_cmd_ops` lets pseudowire modules register netlink create/delete callbacks.
- Exported APIs include tunnel/session lookup, create/register/delete, receive, UDP encapsulation receive, transmit, netlink ops registration, ioctl helper, and socket-to-tunnel lookup.

## Control Flow

The header documents a two-stage lifetime model: create an unregistered tunnel/session, then register it into namespace lookup tables. Deletion is initiated by `l2tp_tunnel_delete()` or `l2tp_session_delete()` and completes asynchronously in the core workqueue. Receive helpers parse sequencing and reorder before calling the pseudowire `recv_skb` callback. Transmit helpers add L2TP headers and send over the tunnel socket.

Pseudowire modules use `l2tp_session_create()` to allocate private storage, set callbacks such as `recv_skb`, `session_close`, and `show`, then call `l2tp_session_register()`. Netlink modules dispatch creation/deletion through `struct l2tp_nl_cmd_ops`. Debugfs calls the `show` callback after printing common session state.

## Dependencies

The header depends on `refcount_t`, socket and destination cache types, `struct sk_buff`, network device constants, and optionally XFRM policy state. It assumes Linux L2TP UAPI enums and constants are visible through included kernel headers in C users of this header.

## Integration Points

`l2tp_core.c` implements the exported functions. `l2tp_netlink.c` uses the configuration structures and pseudowire ops. `l2tp_eth.c` uses private session storage and callbacks. `l2tp_ip.c` and `l2tp_ip6.c` use `l2tp_recv_common()`, `l2tp_v3_session_get()`, `l2tp_sk_to_tunnel()`, and `l2tp_ioctl()`. `l2tp_debugfs.c` uses getters and show callbacks to inspect state.

## Risks

Lifetime correctness depends on callers respecting the lookup APIs' reference ownership rules. `struct l2tp_session` embeds callback pointers and flexible private storage, so pseudowires must initialize callbacks before registration and must not outlive the session. The inline `l2tp_v3_ensure_opt_in_linear()` adjusts packet pointers after `pskb_may_pull()`, which is easy to misuse if callers do not pass both current and original pointers. Header length helpers must remain consistent with transmit header builders and receive parsers.

## Test and Build Signals

Build signals include successful compilation of all L2TP modules that include this header under IPv4-only and IPv6 configurations. Runtime signals include reference-balanced lookup/put usage, correct pseudowire callback invocation, accurate header lengths for L2TPv2, L2TPv3 UDP, and L2TPv3 IP encapsulation, valid stats exposure, and no use-after-free reports during tunnel/session deletion.
