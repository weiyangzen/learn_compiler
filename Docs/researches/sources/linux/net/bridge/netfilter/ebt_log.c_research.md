# Research: sources/linux/net/bridge/netfilter/ebt_log.c

## Purpose
This file implements the legacy ebtables `log` watcher/target for bridge packets. It logs Ethernet, IPv4, IPv6, ARP, and selected port information to syslog or delegates to the netfilter logging API for NFLOG mode.

## Important APIs/data structures
The module registers `struct xt_target ebt_log_tg_reg` with `struct ebt_log_info`. Helpers include `ebt_log_tg_check()`, `print_ports()`, and `ebt_log_packet()`. Local helper structs describe TCP/UDP-like ports and ARP payload layout.

## Control flow
Validation checks log bitmask, loglevel, and null-terminates the prefix. Runtime builds an `nf_loginfo`, then either calls `nf_log_packet()` when `EBT_LOG_NFLOG` is set or emits legacy-formatted kernel log lines under `ebt_log_lock`. The logger conditionally parses IPv4, IPv6, and ARP fields according to log flags and always returns `EBT_CONTINUE`.

## Dependencies
It depends on xtables, ebtables, netfilter logging, IPv4/IPv6/ARP header helpers, spinlocks, and optional IPv6 log support under `CONFIG_BRIDGE_EBT_IP6`.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_LOG` and used as an ebtables watcher in any legacy bridge table. It preserves legacy log formatting instead of always using the generic bridge logger.

## Risks
Logging from non-init network namespaces is suppressed unless `sysctl_nf_log_all_netns` allows it. Prefix termination is required because userspace controls the buffer. Log parsing must tolerate truncated headers. Excessive logging can flood kernel logs despite rule-level rate limiting being external.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_LOG` and optionally IPv6 bridge match support. Runtime tests should log Ethernet-only, IPv4 ports, IPv6 extension-header packets, ARP payloads, NFLOG mode, invalid loglevels, long prefixes, and non-init netns behavior.
