# Research: sources/linux/net/bridge/netfilter/ebt_nflog.c

## Purpose
This file implements the legacy ebtables `nflog` watcher/target, forwarding bridge packet log events to the netfilter logging API using ULOG-style parameters.

## Important APIs/data structures
The module registers `struct xt_target ebt_nflog_tg_reg` and consumes `struct ebt_nflog_info`. Runtime builds `struct nf_loginfo` with copy length, group, threshold, and prefix.

## Control flow
Validation rejects unknown flags and null-terminates the prefix. Runtime fills `nf_loginfo` with `NF_LOG_TYPE_ULOG`, calls `nf_log_packet()` for `PF_BRIDGE` using the current hook and in/out devices, and returns `EBT_CONTINUE`.

## Dependencies
It depends on xtables, bridge ebtables, netfilter logging, and UAPI `ebt_nflog.h`.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_NFLOG` and is used by legacy ebtables rules to send packet metadata to nfnetlink logging backends.

## Risks
Userspace-controlled prefixes must be terminated. Backend availability is outside this module. Incorrect group/threshold values may cause unexpected logging volume or no visible logs depending on userspace listeners.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_NFLOG`. Runtime checks should load nflog rules, observe bridge-family records in an NFLOG listener, test prefix truncation, invalid flags, copy length behavior, and threshold handling.
