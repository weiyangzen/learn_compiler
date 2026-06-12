# Research: sources/linux/net/ipv6/xfrm6_input.c

## Purpose
Handles IPv6 XFRM/IPsec inbound entry points, transport-mode finish, ESP-in-UDP decapsulation, GRO decapsulation, tunnel receive wrappers, and direct state lookup by address.

## Important APIs/Data Structures
- `xfrm6_rcv_spi()`, `xfrm6_rcv_tnl()`, and `xfrm6_rcv()` set IPv6 family metadata in skb control blocks and call `xfrm_input()`.
- `xfrm6_transport_finish()` restores the IPv6 next-header byte after transport-mode processing and reinjects packets through prerouting netfilter when needed.
- `xfrm6_udp_encap_rcv()` and `xfrm6_gro_udp_encap_rcv()` process ESP-in-UDP packets and keepalives.
- `xfrm6_input_addr()` looks up inbound XFRM state by destination/source/protocol, supporting wildcard source/address matches.

## Control Flow
The basic receive path stores tunnel context, family, and destination-address offset before calling the generic XFRM input engine. Transport finish restores the original next header, rebuilds packet length/checksum state after header pushes, handles GRO offload reinjection, and otherwise runs `NF_INET_PRE_ROUTING`. UDP encapsulation first verifies the socket is configured for encapsulation, pulls enough UDP payload to distinguish keepalive, IKE, and ESP payload, removes UDP and optional non-ESP marker bytes, then calls `xfrm6_rcv_encap()`. Address-based input allocates/extends the skb security path, tries exact, wildcard-source, and wildcard-source/destination state lookup, validates direction and lifetime, invokes the state type input callback, records the state, and updates lifetime counters.

## Dependencies
Depends on generic XFRM input/state/policy helpers, IPv6 packet metadata, netfilter IPv6 hooks, UDP socket encapsulation state, GRO infrastructure, and IPv4 counterparts for IPv4 packets arriving on dual-use UDP sockets.

## Integration Points
Exports `xfrm6_rcv_spi()`, `xfrm6_rcv_tnl()`, `xfrm6_rcv()`, and `xfrm6_input_addr()` for tunnel and protocol modules. Calls `xfrm6_rcv_encap()` from `xfrm6_protocol.c` for ESP-in-UDP. Transport finish is registered through the IPv6 XFRM state AF info in `xfrm6_state.c`.

## Risks
ESP-in-UDP classification depends on subtle length and marker checks; errors can leak IKE packets into ESP processing or drop valid keepalives. `xfrm6_transport_finish()` has different async/netfilter/GRO paths and must balance device references when async. `xfrm6_input_addr()` manipulates `sec_path`, state references, and lifetime counters; missing puts or accepting wrong-direction states would be severe. The GRO UDP encap path intentionally flushes non-ESP/IKE-like packets.

## Test/Build Signals
Build signal is IPv6 XFRM/IPsec enabled with UDP encapsulation and netfilter variants. Runtime signals include inbound ESP/AH/IPComp over IPv6, ESP-in-UDP NAT traversal, XFRM transport mode, IPsec tunnel mode, GRO encapsulated ESP, wildcard receive states, and XFRM inbound statistics increments on malformed/no-state packets.
