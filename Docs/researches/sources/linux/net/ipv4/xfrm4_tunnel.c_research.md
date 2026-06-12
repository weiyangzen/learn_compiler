# Research: sources/linux/net/ipv4/xfrm4_tunnel.c

## Purpose
This module implements the IPv4 IPIP XFRM tunnel type and registers IPv4 tunnel receive handlers. It enables XFRM tunnel-mode IPv4-in-IPv4 processing for `XFRM_PROTO_IPIP`.

## Important APIs/data structures
- `ipip_type` is the `struct xfrm_type` registered for `AF_INET` and `IPPROTO_IPIP`.
- `xfrm_tunnel_handler` handles AF_INET tunnel receive with priority 4.
- `xfrm64_tunnel_handler` handles AF_INET6 registration when IPv6 is enabled, with priority 3.
- Module init/exit functions are `ipip_init()` and `ipip_fini()`.

## Control flow
`ipip_init_state()` validates that the XFRM state uses tunnel mode and has no encapsulation, then sets `header_len` to an IPv4 header. `ipip_output()` pushes the skb back to the network header. `ipip_xfrm_rcv()` returns the inner IPv4 protocol from the current IP header.

On module init, the file registers the IPIP XFRM type for AF_INET, then registers the IPv4 tunnel handler, and conditionally registers the IPv6-family tunnel handler. Failure unwinds previously registered pieces. Receive handling calls `xfrm4_rcv_spi()` with `IPPROTO_IPIP` and the outer source address as the SPI value. Exit deregisters handlers in reverse order and unregisters the XFRM type.

## Dependencies
The file depends on skb helpers, module infrastructure, generic XFRM type/tunnel APIs, and IPv4 protocol definitions. IPv6 tunnel handler registration is conditional on `CONFIG_IPV6`.

## Integration points
It integrates with generic XFRM type lookup through `xfrm_register_type()` and with IPv4 tunnel dispatch through `xfrm4_tunnel_register()`. `MODULE_ALIAS_XFRM_TYPE(AF_INET, XFRM_PROTO_IPIP)` allows module autoload for the IPIP XFRM type.

## Risks
The state initializer intentionally rejects non-tunnel modes and additional encapsulation; relaxing those checks would create ambiguous header processing. Init failure paths must unwind in the correct order. The receive SPI choice based on source address must match the lookup expectations of the XFRM tunnel framework.

## Test/build signals
Build signals include module metadata and the XFRM type alias. Runtime signals include module load/unload, tunnel-mode IPIP state creation, rejection of invalid modes or encapsulated states, IPv4 tunnel receive through `xfrm4_rcv_spi`, and correct unwind if handler registration fails.
