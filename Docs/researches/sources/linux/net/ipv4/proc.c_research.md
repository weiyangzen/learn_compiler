# Research: sources/linux/net/ipv4/proc.c

## Purpose
This file implements IPv4-related `/proc/net` statistics files. It exposes socket allocation summaries, SNMP MIB counters, extended netstat counters, ICMP message counters, and MPTCP netstat output for each network namespace.

## Important APIs and data structures
- `sockstat_seq_show()` emits `/proc/net/sockstat`.
- `snmp4_ipstats_list`, `snmp4_ipextstats_list`, `snmp4_tcp_list`, `snmp4_udp_list`, and `snmp4_net_list` map output field names to MIB indexes.
- `icmpmibmap`, `icmp_put()`, and `icmpmsg_put()` format ICMP aggregate and per-type counters.
- `snmp_seq_show()` emits `/proc/net/snmp`.
- `netstat_seq_show()` emits `/proc/net/netstat`.
- `ip_proc_init_net()` and `ip_proc_exit_net()` register and remove per-net proc entries.

## Control flow
Per-network initialization creates `sockstat`, `netstat`, and `snmp` entries under `net->proc_net`, unwinding already-created entries on failure. Reading `sockstat` folds protocol allocation and memory counters for TCP, UDP, RAW, and IPv4 fragments. Reading `snmp` prints header/value pairs for IP, ICMP, ICMP message types, TCP, and UDP. Reading `netstat` prints TCP extended counters and IP extended counters, allocating a temporary buffer for batched per-CPU folding and falling back to individual folding if allocation fails, then appending MPTCP counters.

## Dependencies
The file depends on procfs, seq_file, per-net namespaces, SNMP/MIB helpers, TCP/UDP/RAW protocol objects, ICMP counters, fragment accounting, proto memory accounting, MPTCP stats, and bottom-half-safe counter folding.

## Integration points
`ip_misc_proc_init()` registers the pernet subsystem that creates these proc files. The files are consumed by user-space tools such as `netstat`, `ss`, monitoring agents, and scripts reading `/proc/net/snmp`, `/proc/net/netstat`, and `/proc/net/sockstat`.

## Risks
Output format is a user-space ABI; field ordering and names must remain stable. Counter folding must handle per-CPU updates without inconsistent widths or signedness, such as TCP `MaxConn`. Large counter lists make allocation failure fallback important. Adding/removing MIB fields can break parsers expecting paired header/value lines.

## Test and build signals
Build with procfs and IPv4 should compile the pernet proc registration. Runtime checks should verify all three files exist per namespace, header and value field counts match, counters increase under TCP/UDP/ICMP traffic, allocation-fallback formatting remains valid, and namespace teardown removes entries cleanly.
