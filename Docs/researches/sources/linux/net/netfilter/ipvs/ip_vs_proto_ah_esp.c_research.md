# Research: sources/linux/net/netfilter/ipvs/ip_vs_proto_ah_esp.c

## Purpose

`ip_vs_proto_ah_esp.c` provides IPVS protocol handlers for IPsec AH and ESP traffic. These protocols are treated as related traffic keyed through the ISAKMP UDP port rather than independently scheduled services.

## Important APIs/Data Structures

- `PORT_ISAKMP` is UDP port 500.
- `ah_esp_conn_fill_param_proto()` builds an IPVS connection parameter using UDP/500 endpoints derived from packet direction.
- `ah_esp_conn_in_get()` and `ah_esp_conn_out_get()` look up existing IPVS connections.
- `ah_esp_conn_schedule()` accepts packets without creating new scheduled connections.
- `ip_vs_protocol_ah` and `ip_vs_protocol_esp` are optional `struct ip_vs_protocol` instances.

## Control Flow

For AH/ESP packet lookup, the handler maps packet addresses to an ISAKMP-style UDP connection parameter, respecting inverse packet direction. It then performs inbound or outbound IPVS connection lookup. If no connection is found, it logs a debug message and returns `NULL`. The scheduling hook always sets verdict `NF_ACCEPT` and returns without scheduling because AH/ESP are only handled as related traffic.

## Dependencies

- Depends on IPVS protocol registry and connection lookup helpers.
- Uses netfilter verdict constants and IP protocol constants for AH, ESP, and UDP.
- Reuses `ip_vs_tcpudp_debug_packet()` for debug formatting.

## Integration Points

- `ip_vs_proto.c` registers AH and ESP protocol objects when the corresponding config options are enabled.
- Existing ISAKMP IPVS connections provide the association used to route AH/ESP packets.
- The protocol objects intentionally have no NAT handlers, app hooks, or state transition callbacks.

## Risks

- AH/ESP packets without a corresponding ISAKMP connection are accepted by the IP stack rather than scheduled.
- The implementation assumes UDP/500 ISAKMP association is sufficient for lookup.
- The commented `isakmp_hdr` TODO suggests deeper ISAKMP parsing is not implemented here.

## Test/Build Signals

- Builds when `CONFIG_IP_VS_PROTO_AH` or `CONFIG_IP_VS_PROTO_ESP` is enabled.
- Tests should verify AH/ESP protocol registration, lookup through existing ISAKMP-derived connections, and pass-through behavior for unknown traffic.
- Debug logs identify unknown AH/ESP entries for inbound or outbound lookup paths.
