# Research: sources/linux/net/ipv6/tunnel6.c

## Purpose

`tunnel6.c` implements the generic IP-in-IPv6 tunnel protocol dispatcher. It maintains priority-ordered handler lists for IPv6-in-IPv6, IPv4-in-IPv6, and optional MPLS-in-IPv6 tunnels, exports registration APIs for tunnel modules, registers IPv6 protocol handlers, and forwards receive/error callbacks to the first tunnel handler that accepts a packet.

## Important APIs/Data Structures

- `tunnel6_handlers`, `tunnel46_handlers`, and `tunnelmpls6_handlers` are RCU-protected lists of `struct xfrm6_tunnel` handlers.
- `tunnel6_mutex` serializes registration and deregistration list updates.
- `xfrm6_tunnel_register()` inserts a handler by unique priority for AF_INET6, AF_INET, or AF_MPLS.
- `xfrm6_tunnel_deregister()` removes a previously registered handler and waits for network RCU readers with `synchronize_net()`.
- `tunnel6_rcv()`, `tunnel46_rcv()`, and `tunnelmpls6_rcv()` dispatch received encapsulated packets.
- `tunnel6_err()`, `tunnel46_err()`, and `tunnelmpls6_err()` dispatch ICMPv6 errors.
- `tunnel6_protocol`, `tunnel46_protocol`, and `tunnelmpls6_protocol` register IPv6 next-header protocol handlers.
- Optional `tunnel6_input_afinfo` registers an XFRM input callback for IP-in-IP tunnel errors/callbacks.

## Control Flow

Tunnel modules call `xfrm6_tunnel_register()` with a family and priority. The function selects the correct handler head, walks the RCU list under `tunnel6_mutex`, rejects duplicate priorities, inserts the handler before the first lower-priority entry, and publishes it with `rcu_assign_pointer()`. Deregistration performs the inverse list walk and unlinks the exact handler before synchronizing readers.

Inbound protocol handlers first ensure the skb has enough inner header for the expected family. They iterate the family-specific handler list under RCU and call each `handler->handler(skb)` until one returns zero, meaning consumed. If no handler accepts the packet, the code sends ICMPv6 Destination Unreachable Port Unreachable and frees the skb.

ICMPv6 error handlers iterate the same family-specific lists and call `handler->err_handler()`, returning zero on the first consumer or `-ENOENT` when no tunnel owns the error. When `CONFIG_INET6_XFRM_TUNNEL` is enabled, `tunnel6_rcv_cb()` also fans XFRM input callbacks to registered handlers that provide `cb_handler`.

Module initialization registers IPv6 protocol handlers for `IPPROTO_IPV6`, `IPPROTO_IPIP`, optional `IPPROTO_MPLS`, and optional XFRM input afinfo. Cleanup unregisters those hooks in reverse and logs failures.

## Dependencies

The file depends on IPv6 protocol registration, ICMPv6, XFRM tunnel handler definitions, RCU, mutexes, skb header pull helpers, optional MPLS support, and optional `CONFIG_INET6_XFRM_TUNNEL`.

## Integration Points

IPv6 tunnel implementations register their `struct xfrm6_tunnel` handlers here to receive encapsulated traffic. The IPv6 protocol table calls this dispatcher for IPPROTO_IPV6, IPPROTO_IPIP, and optional IPPROTO_MPLS next headers. XFRM input code can call the registered afinfo callback for tunnel-related policy/error handling.

## Risks

Handler priority must be unique within each family; duplicate priority registration fails. Receive paths rely on handlers consuming or preserving skb ownership exactly according to their return code. Deregistration must wait for RCU readers or a removed module could be called after unload. Fallback ICMPv6 unreachable generation must only happen after validating enough header is present. Optional MPLS and XFRM registration unwind must stay symmetric.

## Test/Build Signals

Build with and without `CONFIG_MPLS` and `CONFIG_INET6_XFRM_TUNNEL`. Runtime signals include successful registration and duplicate-priority rejection, packet dispatch to higher-priority handlers first, ICMPv6 unreachable when no handler accepts a packet, error callback dispatch, handler removal under traffic without use-after-free, and module init cleanup when later protocol registration fails.
