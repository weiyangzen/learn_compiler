# Research: sources/linux/net/netfilter/ipvs/ip_vs_proto.c

## Purpose

`ip_vs_proto.c` is the central IPVS protocol registry and per-network namespace protocol data manager. It registers compiled protocol handlers, allocates per-netns protocol data, propagates timeout mode changes, resolves state names, and provides common TCP/UDP-style packet debug formatting.

## Important APIs/Data Structures

- `ip_vs_proto_table` is the global hash table of `struct ip_vs_protocol`.
- `register_ip_vs_protocol()` and `unregister_ip_vs_protocol()` manage global protocol handlers during IPVS module load/unload.
- `register_ip_vs_proto_netns()` and `unregister_ip_vs_proto_netns()` allocate and free `struct ip_vs_proto_data` for a namespace.
- `ip_vs_proto_get()` and `ip_vs_proto_data_get()` resolve protocol handlers and per-netns data.
- `ip_vs_protocol_timeout_change()` calls protocol `timeout_change` hooks.
- `ip_vs_state_name()` returns protocol or template state names.
- `ip_vs_tcpudp_debug_packet()` formats IPv4/IPv6 packet endpoints for debug logs.

## Control Flow

Global initialization registers each compiled protocol handler selected by `CONFIG_IP_VS_PROTO_*` and logs the protocol list. Per-netns initialization iterates the same set, allocates `ip_vs_proto_data`, sets its protocol pointer and app counter, then invokes protocol-specific `init_netns`. If any protocol initialization fails, previously registered per-netns data is cleaned up.

Cleanup walks hash tables and unregisters all entries. State-name lookup distinguishes connection templates from protocol connections, using template state names for templates and protocol `state_name` callbacks otherwise.

## Dependencies

- Depends on protocol objects defined in `ip_vs_proto_tcp.c`, `ip_vs_proto_udp.c`, `ip_vs_proto_sctp.c`, and `ip_vs_proto_ah_esp.c`.
- Uses kernel skb header access, IPv4/IPv6 header definitions, proc/stat includes, and IPVS common types.
- Uses per-netns `netns_ipvs->proto_data_table`.

## Integration Points

- IPVS packet processing uses protocol handlers for scheduling, NAT handlers, state transitions, app binding, and debug output.
- Protocol-specific application helper registration stores per-netns app lists in `ip_vs_proto_data`.
- Sysctl or control paths can call `ip_vs_protocol_timeout_change()` to switch timeout behavior.

## Risks

- The file assumes protocols are registered/unregistered only during IPVS module load/unload, so the global protocol table has no runtime lock.
- Per-netns initialization must remain ordered with netns IPVS setup because protocol data is stored inside `netns_ipvs`.
- Debug packet parsing must handle truncated headers and fragments without dereferencing invalid skb data.

## Test/Build Signals

- Boot/module logs show `Registered protocols (...)`.
- Tests should verify protocol lookup, per-netns init/cleanup failure unwinding, state-name reporting, and timeout-change propagation.
- Packet debug paths can be validated with IPv4, IPv6, fragments, and truncated skb cases in debug builds.
