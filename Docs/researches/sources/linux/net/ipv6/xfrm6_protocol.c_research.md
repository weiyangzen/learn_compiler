# Research: sources/linux/net/ipv6/xfrm6_protocol.c

## Purpose
Implements the IPv6 XFRM protocol multiplexer for ESP, AH, and IPComp, including inet6 protocol registration, priority-ordered handler chains, encapsulated receive dispatch, error dispatch, and XFRM input AF registration.

## Important APIs/Data Structures
- `esp6_handlers`, `ah6_handlers`, and `ipcomp6_handlers` are RCU handler lists keyed by protocol.
- `xfrm6_protocol_register()` and `xfrm6_protocol_deregister()` add/remove `struct xfrm6_protocol` handlers by priority.
- `xfrm6_rcv_encap()` dispatches ESP/AH/IPComp packets received through encapsulation paths.
- `esp6_protocol`, `ah6_protocol`, and `ipcomp6_protocol` are `inet6_protocol` shims installed only while handlers exist.
- `xfrm6_input_afinfo` registers the IPv6 callback path with generic XFRM input.

## Control Flow
Registration validates the protocol, locks the global mutex, detects whether the inet6 protocol shim must be added, inserts the handler in descending priority order, then calls `inet6_add_protocol()` if this is the first handler. Receive handlers walk the RCU list until a handler returns anything other than `-EINVAL`; otherwise they send ICMPv6 port-unreachable and drop the skb. Encapsulated receive sets IPv6 XFRM skb metadata, ensures a destination route exists for packets that entered without one, then performs the same handler-chain dispatch. Deregistration removes the handler, deletes the inet6 protocol shim when the list becomes empty, unlocks, and waits with `synchronize_net()`.

## Dependencies
Depends on IPv6 protocol registration, IPv6 route input lookup, ICMPv6, RCU, mutex serialization, and generic XFRM input callbacks.

## Integration Points
Exports handler registration functions for ESP/AH/IPComp modules and exports `xfrm6_rcv_encap()` for UDP encapsulation receive. `xfrm6_protocol_init()` is called from `xfrm6_init()` and registers the IPv6 input AF callback used by generic XFRM. The inet6 protocol handlers bridge the IPv6 packet layer to protocol-specific XFRM implementations.

## Risks
Handler priority conflicts return `-EEXIST`, so module ordering and priority uniqueness matter. Registration adds the handler to the RCU list before attempting `inet6_add_protocol()`, so failure handling around `-EAGAIN` is delicate. Receive paths free skb on no handler and emit ICMPv6; callers must not reuse skb after dispatch. Route lookup in encapsulated receive assumes IPv6 headers are present and can drop packets on route errors.

## Test/Build Signals
Build signal is IPv6 XFRM protocol support. Runtime signals include loading/unloading ESP6/AH6/IPComp6 handlers, inbound packets with no protocol handler producing ICMPv6 unreachable, encapsulated ESP-in-UDP dispatch, protocol error handling, and clean handler deregistration under traffic.
