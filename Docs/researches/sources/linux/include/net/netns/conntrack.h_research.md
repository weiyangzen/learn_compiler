# Research: sources/linux/include/net/netns/conntrack.h

## Purpose
Defines conntrack per-network-namespace protocol timeout policy, sysctl flags, stats, event callbacks, and optional protocol-specific state.

## Important APIs/Data Structures
Structures cover generic, TCP, UDP, ICMP, SCTP, and GRE timeout sets; `struct nf_ip_net` groups protocol settings; `struct netns_ct` stores event-work state, sysctl toggles, per-CPU conntrack stats, RCU event notifier, protocol settings, and optional label usage counter.

## Control Flow
Namespace setup initializes protocol timeout arrays and sysctl toggles. Conntrack packet processing consults per-protocol timeout settings and updates stats. Event delivery uses the RCU notifier callback, and optional labels count tracks label resource usage.

## Dependencies
Depends on conntrack TCP/SCTP constants, list/nulls lists, atomics, workqueues, seqlocks, per-CPU stats, and feature conditionals for events, labels, SCTP, GRE, and flow-table offload timeouts.

## Integration Points
Embedded in `struct net` as conntrack namespace state and consumed by conntrack protocol handlers, event delivery, labels, and flow offload timeout policy.

## Risks
Timeout arrays must match protocol enum maxima. Event notifier is RCU protected. Sysctl booleans affect validation, accounting, checksums, timestamps, and logging, so namespace defaults matter for behavior and performance.

## Test/Build Signals
Runtime signals include protocol-specific timeout changes through sysctl, updated conntrack stats, event callback delivery, label usage accounting, and optional offload timeout use.
