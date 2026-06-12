# Research: sources/linux/include/uapi/linux/snmp.h

## Purpose
`snmp.h` defines numeric indexes for Linux networking SNMP/MIB counters. These enums back `/proc/net/snmp`, `/proc/net/netstat`, netlink/stat reporting, and kernel networking statistics arrays.

## Important APIs/Data Structures
The header contains enums for IP, ICMP, TCP, UDP, Linux extended, Linux MPTCP, ICMP message, IPv6, IPv6 extended, ICMPv6, ICMPv6 message, UDP-Lite, and related MIB groups. Max constants such as `__ICMPMSG_MIB_MAX` and `__ICMP6MSG_MIB_MAX` reserve ranges for all 8-bit ICMP type counters.

## Control Flow
There is no executable flow. Kernel networking code increments counters by enum index, and reporting code maps those indexes to exported statistic names. Userspace reads the exported tables and interprets values according to the stable ordering.

## Dependencies
The header is self-contained and depends semantically on kernel networking statistic arrays and proc/netstat formatters.

## Integration Points
Integration points include IPv4/IPv6 protocol stacks, TCP/UDP/MPTCP/SCTP-adjacent monitoring, `/proc` networking files, SNMP exporters, observability agents, and regression tests for network counters.

## Risks
Counter index stability is critical. Reordering enum values would corrupt userspace interpretation of statistics. Some counters are protocol- or configuration-dependent, so monitoring systems must handle missing or zero fields across kernel versions.

## Test/Build Signals
Signals include kernel networking builds, proc/netstat formatting tests, traffic-driven counter increment tests for TCP/UDP/IP/ICMP, MPTCP counter tests when enabled, and userspace exporter compatibility checks.

