# Research: sources/linux/net/l2tp/l2tp_ppp.c

## Purpose
This file implements PPP over L2TP sockets for the PPPOX family. It lets userspace create PPPoL2TP session sockets, attach them to L2TP tunnels, exchange PPP payloads through either socket I/O or the generic PPP channel layer, configure session behavior, expose legacy statistics, and register the PPP pseudowire with the L2TP core.

## Important APIs/data structures
Key private state is `struct pppol2tp_session`, embedded in `struct l2tp_session` private storage and containing the owning pid plus an RCU-protected PPPoX socket pointer. Socket operations are provided by `pppol2tp_ops`; protocol registration uses `struct pppox_proto pppol2tp_proto`; PPP integration uses `struct ppp_channel_ops pppol2tp_chan_ops`. Connection setup normalizes several sockaddr variants into `struct l2tp_connect_info`. User-visible controls include `PPPIOCGL2TPSTATS`, `PPPOL2TP_SO_RECVSEQ`, `PPPOL2TP_SO_SENDSEQ`, `PPPOL2TP_SO_LNSMODE`, `PPPOL2TP_SO_REORDERTO`, and the deprecated debug options.

## Control flow
`pppol2tp_create()` allocates and initializes a PPPOX socket. `pppol2tp_connect()` parses the supplied sockaddr, finds or creates the tunnel, finds or creates a PPP L2TP session, registers the PPP channel for nonzero session IDs, stores the session in `sk_user_data`, and marks the socket connected. Receive traffic enters through the L2TP session `recv_skb` callback, strips optional PPP address/control bytes, then either calls `ppp_input()` for bound PPP channels or queues the skb on the session socket. Transmit traffic comes from `sendmsg()` or `pppol2tp_xmit()`, prepends PPP address/control bytes, reserves L2TP/UDP/IP headroom, and calls `l2tp_xmit_skb()`.

Release and session close paths detach the socket from the session with RCU-safe pointer clearing, delete the L2TP session, unregister PPP state through `pppox_unbind_sock()`, and drop held references. Socket options branch between special tunnel-management sockets with zero session IDs and normal session sockets. Optional procfs iteration emits legacy `/proc/net/pppol2tp` output for L2TPv2 tunnels and sessions. Module init registers per-net proc hooks, the sock proto, the PPPOX protocol, and optional L2TPv3 netlink pseudowire operations.

## Dependencies
The implementation depends on the L2TP core (`l2tp_core.h`, tunnel/session lookup, registration, stats, transmit, netlink hooks), PPPOX/PPP channel APIs, socket locking and RCU helpers, skb allocation/copying, UDP/IP tunnel metadata, procfs/seq_file when enabled, IPv6 sockaddr variants when enabled, and L2TPv3 netlink support under `CONFIG_L2TP_V3`.

## Integration points
Userspace reaches this module through `socket(AF_PPPOX, ..., PX_PROTO_OL2TP)`, `connect()`, `sendmsg()`, `recvmsg()`, ioctls, and socket options. The PPP core reaches it through `ppp_register_net_channel()` and `.start_xmit`. The L2TP core reaches it through session callbacks, pseudowire module aliases, tunnel/session registration, and optional netlink session creation. Debug and diagnostics integrate with per-net procfs and L2TP debugfs session display.

## Risks
Reference lifetimes are delicate because sockets and sessions point at each other using RCU and explicit refcounts. Connect failure cleanup must correctly delete newly created sessions or tunnels without deleting pre-existing objects. Header sizing must stay aligned with L2TP sequence-number options because PPP device registration relies on the largest possible header length. `sendmsg()` and `xmit()` both mutate skb headroom and must leave ownership clear on error. The special zero-session tunnel-management socket shares many code paths with normal sessions and can easily receive session-only operations if guards regress.

## Test/build signals
Build signals include `CONFIG_PPPOL2TP`, PPPOX, PPP, L2TP core, optional `CONFIG_L2TP_V3`, `CONFIG_PROC_FS`, and IPv6 combinations. Runtime smoke tests should cover creating a tunnel-management socket, connecting a data session, PPP channel registration, socket send/receive, PPP-bound transmit/receive, getsockopt/setsockopt for sequence and reorder settings, `PPPIOCGL2TPSTATS`, procfs output when enabled, and cleanup after closing sockets before or after tunnel/session deletion.
