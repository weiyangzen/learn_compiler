# Research: sources/linux/net/sched/act_ctinfo.c

## Purpose
This file implements the `ctinfo` tc action, copying selected information from conntrack marks into packet DSCP fields and/or `skb->mark`.

## Important APIs/Data Structures
- `tcf_ctinfo_act()` is the packet action.
- `tcf_ctinfo_dscp_set()` writes DSCP from connmark bits while preserving ECN.
- `tcf_ctinfo_cpmark_set()` copies a masked connmark to `skb->mark`.
- `struct tcf_ctinfo_params` stores masks, mode bits, zone, net namespace, and action.
- Atomic counters track DSCP set/error and cpmark set operations.

## Control Flow
Initialization validates nested attributes, requires a contiguous six-bit DSCP mask when present, rejects overlapping DSCP state masks, allocates or reuses an action, and swaps RCU params under lock. Execution updates stats, validates IPv4/IPv6 header availability, obtains existing conntrack or tuple-searches in the configured zone, conditionally updates DSCP if the state mask permits, optionally copies mark bits, releases lookup references, and returns the configured action.

## Dependencies
The file depends on conntrack, conntrack marks/zones, IPv4/IPv6 DS field helpers, skb writeability, tc action infrastructure, RCU, and netlink parsing.

## Integration Points
Built by `CONFIG_NET_ACT_CTINFO`, it is used in tc pipelines to restore QoS metadata from conntrack state, often on ingress before qdisc classification.

## Risks
Incorrect masks can corrupt DSCP/mark semantics; the initializer prevents common invalid DSCP masks. DSCP updates can fail if skb data is not writable, tracked by an error counter. Missing conntrack results in no metadata copy.

## Test/Build Signals
Build requires conntrack mark support. Runtime tests should cover DSCP-only, cpmark-only, combined modes, mask validation failures, IPv4/IPv6 updates, zone lookup, stats dump, and cleanup.
