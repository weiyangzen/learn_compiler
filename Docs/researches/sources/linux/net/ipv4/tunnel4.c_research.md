# Research: sources/linux/net/ipv4/tunnel4.c

## Purpose

`tunnel4.c` provides the generic IPv4 XFRM tunnel protocol dispatch library. It lets tunnel handlers register by address family and priority, dispatches IPIP/IPv6/MPLS-in-IPv4 receive and error events to those handlers, and registers the corresponding IPv4 protocol handlers and optional XFRM input callback.

## Important APIs/Data Structures

- RCU handler lists: `tunnel4_handlers`, `tunnel64_handlers`, and `tunnelmpls4_handlers`.
- `tunnel4_mutex` serializes list updates.
- `fam_handlers()` maps `AF_INET`, `AF_INET6`, and other/MPLS families to a handler-list head.
- Exported APIs `xfrm4_tunnel_register()` and `xfrm4_tunnel_deregister()` add and remove `struct xfrm_tunnel` handlers by priority.
- `net_protocol` instances register handlers for `IPPROTO_IPIP`, `IPPROTO_IPV6`, and `IPPROTO_MPLS` when enabled.
- Optional `xfrm_input_afinfo tunnel4_input_afinfo` provides callback integration for XFRM tunnel input.

## Control Flow

Registration takes `tunnel4_mutex`, walks the selected RCU list in priority order, rejects duplicate priorities, inserts the handler before the first lower-priority entry, and publishes it with `rcu_assign_pointer()`. Deregistration unlinks the matching handler, releases the mutex, and calls `synchronize_net()` before returning.

Receive handlers first ensure enough linear header bytes are present with `pskb_may_pull()`. They walk the relevant handler list under RCU and call each handler's `handler(skb)` until one returns zero. If none accept the packet, they send ICMP port unreachable and free the SKB.

Error handlers similarly walk the list and call `err_handler(skb, info)` until one returns zero, otherwise returning `-ENOENT`. With `CONFIG_INET_XFRM_TUNNEL`, `tunnel4_rcv_cb()` dispatches XFRM input callbacks to handlers that provide `cb_handler`.

Module init registers available protocol handlers and optional XFRM AF info, unwinding registrations on failure. Module exit unregisters in reverse order and logs failures.

## Dependencies

The file depends on module/init APIs, mutexes, RCU, SKB helpers, ICMP, IPv4 protocol registration from `<net/protocol.h>`, XFRM tunnel types from `<net/xfrm.h>`, and optional IPv6/MPLS/XFRM configs.

## Integration Points

- XFRM tunnel implementations call `xfrm4_tunnel_register()` to receive IPIP, IPv6-in-IPv4, or MPLS-in-IPv4 packets.
- IPv4 protocol dispatch calls the registered `net_protocol` receive and error handlers.
- XFRM input can call `tunnel4_rcv_cb()` when `CONFIG_INET_XFRM_TUNNEL` is enabled.
- ICMP errors are generated for unhandled encapsulated packets.

## Risks

- Handler priorities must be unique per family; duplicate priorities fail with `-EEXIST`.
- Deregistration waits with `synchronize_net()`, but handler owners still need to ensure object lifetime across callbacks.
- The family mapping treats non-IPv4 and non-IPv6 as the MPLS list; callers must pass expected families.
- Receive fallback frees the SKB after ICMP, so handlers must return zero only when they consumed ownership correctly.
- Init unwind paths must remain symmetric across optional IPv6/MPLS/XFRM configs.

## Test/Build Signals

- Build matrix should include IPv6 on/off, MPLS on/off, and `CONFIG_INET_XFRM_TUNNEL` on/off.
- Tests should register handlers with ordered priorities, reject duplicates, deregister safely under traffic, dispatch receive and error callbacks, and verify ICMP/drop behavior when no handler accepts a packet.
- Module init failure injection around `inet_add_protocol()` and `xfrm_input_register_afinfo()` validates unwind correctness.
