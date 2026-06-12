# Research: sources/linux/include/uapi/linux/ip_vs.h

## Purpose
`ip_vs.h` defines the UAPI for IP Virtual Server, including legacy socket option structures and the generic netlink command/attribute model used to manage virtual services, real destinations, sync daemons, tunnel modes, and statistics.

## Important APIs/Data Structures
Legacy structs include `ip_vs_service_user`, `ip_vs_dest_user`, `ip_vs_stats_user`, `ip_vs_getinfo`, `ip_vs_service_entry`, `ip_vs_dest_entry`, `ip_vs_get_dests`, `ip_vs_get_services`, `ip_vs_timeout_user`, and `ip_vs_daemon_user`. Generic netlink definitions include `IPVS_GENL_NAME`, command enums such as `IPVS_CMD_NEW_SERVICE`, nested command attributes, service attributes, destination attributes, daemon attributes, stats attributes, and info attributes. Flags define service persistence, destination availability, forwarding modes, sync daemon states, and tunnel encapsulation behavior.

## Control Flow
Management tools create or update a virtual service, add destinations, tune timeouts, start or stop sync daemons, and query counters. The legacy path uses `setsockopt`/`getsockopt` command numbers rooted at `IP_VS_BASE_CTL`; the newer path sends generic netlink commands with nested attributes for service, destination, daemon, and stats payloads.

## Dependencies
The header includes `<linux/types.h>` for UAPI integer and big-endian types. It does not include netlink headers directly but defines the names, commands, and attributes consumed by generic netlink users.

## Integration Points
It integrates with LVS/IPVS kernel load balancing, ipvsadm or equivalent management tools, netfilter connection tracking through `IP_VS_CONN_F_NFCT`, synchronization daemons, tunneling modes such as IPIP/GUE/GRE, and monitoring systems that consume service and destination counters.

## Risks
Legacy socket options and generic netlink represent overlapping control planes, so structure/attribute translation must preserve flags and byte order. Flexible array query structures require correct sizing. Only selected connection flags propagate to backup servers, and tunnel flags must match the forwarding method.

## Test/Build Signals
Tests should compile both legacy and netlink consumers, verify `IP_VS_VERSION_CODE`, add/query/delete services and destinations, validate stats attributes, exercise daemon state reporting, and confirm tunnel flag encoding for all defined tunnel types.
