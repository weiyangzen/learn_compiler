# Research: sources/linux/net/sched/act_connmark.c

## Purpose
This file implements the `connmark` tc action, which restores `skb->mark` from a matching netfilter conntrack mark.

## Important APIs/Data Structures
- `tcf_connmark_act()` performs conntrack lookup and mark copy.
- `tcf_connmark_init()` creates/replaces action parameters.
- `struct tcf_connmark_parms` stores net namespace, zone, and action.
- `act_connmark_ops` registers kind `"connmark"`.

## Control Flow
Execution updates tc stats, identifies IPv4 or IPv6 packets, first uses any existing skb conntrack, and otherwise builds a tuple and searches conntrack in the configured zone. On match it copies `ct->mark` to `skb->mark`, increments overlimit stats as a marked-packet counter, releases any found reference, and returns the configured action. Initialization parses `TCA_CONNMARK_PARMS`, allocates or finds an action, validates the control action, and swaps RCU-managed params under lock.

## Dependencies
The file depends on `NF_CONNTRACK`, `NF_CONNTRACK_MARK`, conntrack zones, tc action APIs, netlink parsing, IPv4/IPv6 protocol detection, and RCU parameter lifetime.

## Integration Points
Kconfig gates it through `CONFIG_NET_ACT_CONNMARK`; Makefile builds `act_connmark.o`. It integrates with tc classifier action chains and netfilter conntrack state.

## Risks
Packets without IPv4/IPv6 headers or without conntrack simply pass with the configured action. Zone mismatches result in no mark restoration. RCU-managed params must outlive concurrent action execution.

## Test/Build Signals
Build requires tc actions plus conntrack mark support. Runtime tests should verify existing-ct and tuple-lookup paths, zone selection, mark restoration, dump output, replace behavior, and cleanup.
