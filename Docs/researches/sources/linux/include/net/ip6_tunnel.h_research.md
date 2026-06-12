# Research: sources/linux/include/net/ip6_tunnel.h

## Purpose
This header defines IPv6 tunnel device parameters, runtime state, encapsulation operations, and transmit/receive helper contracts for IPv6 tunnel implementations such as IP6 tunnels and GRE-like users.

## Important APIs and Data Structures
- `struct __ip6_tnl_parm` stores user/kernel tunnel configuration: name, link, protocol, encap limit, hop limit, metadata collection, flowinfo, endpoint addresses, input/output tunnel flags and keys, fwmark, and ERSPAN fields.
- `struct ip6_tnl` stores the live tunnel device, net namespace, cached flow, dst cache, GRO cells, error counters, GRE sequence state, header lengths, encap configuration, and link index.
- `struct ip6_tnl_encap_ops` is the pluggable encapsulation vtable for header length, header construction, and error handling.
- APIs include `ip6_tnl_encap_add_ops`, `ip6_tnl_encap_del_ops`, `ip6_tnl_encap_setup`, `ip6_tnl_rcv`, `ip6_tnl_xmit`, capability checks, link-net/iflink helpers, MTU change, and TLV encapsulation-limit parsing.
- Inline helpers `ip6_encap_hlen`, `ip6_tnl_encap`, and `ip6tunnel_xmit` perform RCU lookup of encap ops and final local IPv6 output with recursion protection and stats.

## Control Flow
Tunnel setup fills `struct ip6_tnl` and registers any encapsulation operation type. Transmit computes control/capability checks, optionally calls the encap `build_header` callback, then sends through `ip6_local_out` using `ip6tunnel_xmit`. Receive validates tunnel endpoints with `ip6_tnl_rcv_ctl`, processes metadata/GRO, and calls protocol-specific receive handling.

## Dependencies
The header depends on IPv6 headers, netdevice, tunnel UAPI, common IP tunnel helpers, dst cache, GRO cells, and `CONFIG_INET`. It shares `struct ip_tunnel_encap` and tunnel flag bitmap helpers from `ip_tunnels.h`.

## Integration Points
It integrates tunnel netdevices with the IPv6 output path, common tunnel encapsulation modules, FOU/GUE-like encap handlers, metadata dsts, GRO, ERSPAN fields, per-device stats, and recursion detection shared with IP tunnel infrastructure.

## Risks
Encapsulation ops are RCU protected and indexed by type; invalid type bounds or missing callbacks return `-EINVAL`. `ip6tunnel_xmit` must clear skb control state and enforce recursion limits to avoid route loops and corrupted IPv6 skb metadata. Header length fields must stay synchronized with encap changes and MTU calculations.

## Test and Build Signals
Build with `CONFIG_INET` and IPv6 tunnel users. Runtime signals include encap op registration, tunnel creation/change, IPv6 tunnel receive and transmit, recursion-limit drops, PMTU/MTU changes, metadata collection, and ERSPAN parameter handling.
