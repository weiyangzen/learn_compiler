# Research: sources/linux/net/netfilter/nf_log_syslog.c

## Purpose
`nf_log_syslog.c` implements concrete Netfilter packet loggers that emit syslog-style printk lines for IPv4, IPv6, ARP, bridge, and netdev families.

## Important APIs/data structures
- `default_loginfo` supplies default log level and log flags.
- `nf_arp_logger`, `nf_ip_logger`, `nf_ip6_logger`, `nf_netdev_logger`, and `nf_bridge_logger` are `struct nf_logger` registrations.
- `dump_arp_packet()`, `dump_ipv4_packet()`, `dump_ipv6_packet()`, `dump_mac_header()`, and transport dump helpers format protocol fields into `struct nf_log_buf`.
- `nf_log_syslog_net_ops` binds default loggers per namespace.

## Control flow
Each logger first checks `nf_log_allowed()` to avoid non-init namespace syslog flooding unless `sysctl_nf_log_all_netns` is enabled. It opens a log buffer, applies default loginfo if needed, writes common IN/OUT and bridge physical-device fields, optionally dumps MAC information, then dumps protocol-specific fields. IPv4 and IPv6 dumpers walk headers defensively with `skb_header_pointer()`, report truncation/incomplete state, and recurse one level into ICMP/ICMPv6 embedded packets.

Module init registers per-net default bindings and then registers all logger implementations globally. Exit unregisters per-net operations first, then unregisters the loggers.

## Dependencies
The file depends on `nf_log.c` buffer and registry APIs, skb header accessors, ARP/IP/IPv6/TCP/UDP/ICMP/AH/ESP structures, bridge netfilter helpers, namespace sysctl `sysctl_nf_log_all_netns`, and xt_LOG flag definitions.

## Integration points
Rules using LOG-style Netfilter logging resolve to these logger names (`nf_log_ipv4`, `nf_log_ipv6`, `nf_log_arp`, `nf_log_netdev`, `nf_log_bridge`). The module aliases allow logger autoload by family/log type.

## Risks
Packet logging runs in sensitive paths, so every header read must tolerate truncation and fragmentation. Log buffer size is finite; excessive field additions can trigger the shared buffer overflow warning. Namespace flood protection may surprise users who expect logs from containers unless the sysctl is enabled. Recursive ICMP formatting is intentionally limited to one level.

## Test/build signals
Build coverage should include IPv6, bridge netfilter, and LOG target configurations. Runtime tests should log IPv4, IPv6, ARP, bridge, netdev, fragmented, truncated, and ICMP error packets and verify output fields, prefix levels, namespace gating, and module alias loading.
