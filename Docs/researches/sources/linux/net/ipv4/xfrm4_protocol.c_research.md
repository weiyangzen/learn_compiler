# Research: sources/linux/net/ipv4/xfrm4_protocol.c

## Purpose
This file is the IPv4 XFRM protocol multiplexer for ESP, AH, and IPComp. It registers IPv4 `net_protocol` handlers with the IP layer as needed and maintains priority-ordered XFRM handler chains for each protocol.

## Important APIs/data structures
- RCU handler heads: `esp4_handlers`, `ah4_handlers`, and `ipcomp4_handlers`.
- `xfrm4_protocol_register()` and `xfrm4_protocol_deregister()` are exported for protocol implementations.
- `xfrm4_rcv_encap()` is exported for UDP-encapsulated XFRM input.
- `esp4_protocol`, `ah4_protocol`, and `ipcomp4_protocol` are IPv4 `net_protocol` dispatchers.
- `xfrm4_input_afinfo` registers the family callback for generic XFRM input completion.

## Control flow
Incoming native ESP/AH/IPComp packets enter the corresponding `xfrm4_*_rcv()` wrapper. Each wrapper clears the IPv4 tunnel pointer, walks the appropriate RCU handler list in priority order, and returns the first handler result that is not `-EINVAL`. If no handler accepts the packet, the code sends ICMP port unreachable and frees the skb.

UDP-encapsulated receive enters `xfrm4_rcv_encap()`. It initializes XFRM skb control fields for AF_INET and IPv4 destination offset, routes the skb if it lacks a dst, then asks registered handlers to process the encapsulated packet with protocol, SPI, and encapsulation type. Failure also produces ICMP port unreachable and drops the skb.

Registration takes `xfrm4_protocol_mutex`, checks that the protocol is supported, inserts by descending priority while rejecting duplicate priority, and if this is the first handler, calls `inet_add_protocol()`. Deregistration removes the handler, deletes the IP protocol when the chain becomes empty, unlocks, and calls `synchronize_net()`.

## Dependencies
The file depends on IPv4 protocol registration, ICMP, RCU, mutex protection, and XFRM core handler structures. It supports only `IPPROTO_ESP`, `IPPROTO_AH`, and `IPPROTO_COMP`.

## Integration points
ESP/AH/IPComp modules register their handlers here. `xfrm4_input.c` uses `xfrm4_rcv_encap()` for ESP-in-UDP. `xfrm4_policy.c` calls `xfrm4_protocol_init()` so generic XFRM input can call back through `xfrm4_rcv_cb()`.

## Risks
Handler ordering is priority-sensitive and duplicate priorities are rejected. `inet_add_protocol()` is called after unlocking, so failure can leave a handler linked while returning `-EAGAIN`; callers must handle registration failures carefully. Deregistration must wait for RCU readers before handler memory can be freed.

## Test/build signals
Build signals include exported protocol registration symbols and `xfrm_input_register_afinfo()` during init. Runtime signals include ESP/AH/IPComp module load/unload, native protocol receive, UDP-encapsulated receive, ICMP generation for unhandled protocols, and correct behavior when multiple handlers register different priorities.
