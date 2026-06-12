# Research: sources/linux/include/net/snmp.h

## Purpose
This header defines in-kernel SNMP/MIB counter table structures and per-CPU/atomic update macros for IP, ICMP, TCP, UDP, Linux, XFRM, and TLS networking statistics.

## Important APIs/data structures
- `struct snmp_mib` maps statistic names to entry numbers; `SNMP_MIB_ITEM()` initializes entries.
- MIB structures include `ipstats_mib`, `icmp_mib`, `icmpmsg_mib`, `icmpv6_mib`, `icmpv6_mib_device`, `icmpv6msg_mib`, `icmpv6msg_mib_device`, `tcp_mib`, `udp_mib`, `linux_mib`, `linux_xfrm_mib`, and `linux_tls_mib`.
- Declaration macros create per-CPU or atomic statistic storage.
- Update macros increment, decrement, add, and update packet/octet pairs, with special 64-bit handling on 32-bit systems using `u64_stats_sync`.

## Control flow
Callers update per-CPU counters directly with `this_cpu_*` or `__this_cpu_*` macros. On 32-bit builds, 64-bit IP stats updates enter a `u64_stats_update_begin/end()` section and the public macros disable bottom halves around the update.

## Dependencies
The header depends on Linux SNMP enum definitions, cache/SMP helpers, and `u64_stats_sync` for 64-bit-safe counter updates.

## Integration points
Networking protocols include this header for common counter storage and update macros. SCTP uses it through `SCTP_INC_STATS` wrappers in `sctp.h`; IP/ICMP/TCP/UDP export paths can map arrays to `/proc` or other reporting interfaces.

## Risks
Using the wrong macro variant can break preemption/bottom-half assumptions or produce torn 64-bit reads on 32-bit systems. MIB arrays must keep the `mibs` field first for expected access patterns. Packet/octet basefield macros require naming conventions such as `PKTS` and `OCTETS`.

## Test/build signals
Build signals include 32-bit and 64-bit configurations and protocol MIB enum consistency. Runtime signals include counter changes under packet traffic, packet/octet pair updates, atomic ICMP message counters, and stable reads from proc/stat export paths.
