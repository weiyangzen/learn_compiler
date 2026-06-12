# Research: sources/linux/include/net/netns/mib.h

## Purpose
Defines per-network-namespace SNMP/MIB statistics blocks for IP, TCP, Linux networking, UDP, ICMP, IPv6, XFRM, TLS, and MPTCP.

## Important APIs/Data Structures
`struct netns_mib` uses `DEFINE_SNMP_STAT` and `DEFINE_SNMP_STAT_ATOMIC` for protocol-specific MIB structures and stores an IPv6 device SNMP proc entry when IPv6 is enabled.

## Control Flow
Namespace initialization allocates per-CPU SNMP stat blocks. Protocol paths increment counters, and procfs or stats readers aggregate them for userspace.

## Dependencies
Depends on `net/snmp.h`, protocol MIB structures, and Kconfig options for IPv6, XFRM statistics, TLS, and MPTCP.

## Integration Points
Embedded in `struct net` as the central statistics storage for many network protocols.

## Risks
Atomic and non-atomic stat families must be updated with the correct macros. Optional stats pointers exist only under matching configs.

## Test/Build Signals
Runtime signals include protocol counters increasing under traffic and per-namespace stat visibility through procfs or netlink stats readers.
