# Research: sources/linux/include/net/netns/netfilter.h

## Purpose
Defines per-network-namespace netfilter state: proc/sysctl entries, per-family logger bindings, hook entry arrays, and defragmentation user counts.

## Important APIs/Data Structures
`struct netns_nf` stores optional proc entry, RCU logger pointers by protocol family, sysctl directory headers including lwtunnel when enabled, RCU hook arrays for IPv4, IPv6, ARP, and bridge families, and optional IPv4/IPv6 defrag user counts.

## Control Flow
Hook registration replaces family/hook arrays under RCU. Packet paths read hook arrays to run netfilter callbacks. Logger binding updates per-family logger pointers. Defrag users count feature consumers.

## Dependencies
Depends on netfilter protocol/hook constants, RCU hook entry types, logger types, procfs, sysctl, lwtunnel, ARP/bridge family options, and defrag options.

## Integration Points
Embedded in `struct net` and consumed by netfilter core, nf_log, nftables/iptables hook registration, bridge/ARP hooks, and defrag modules.

## Risks
Hook arrays are RCU protected; freeing old entries requires grace periods. Family arrays are conditional and must match protocol support. Defrag user counters must be balanced to avoid disabling defrag while users remain.

## Test/Build Signals
Runtime signals include registered hooks firing per namespace/family, logger binding changes, proc/sysctl nodes, and defrag user counts tracking module usage.
