# Research: sources/linux/include/net/mptcp.h

## Purpose
This header exposes the TCP-facing Multipath TCP interface. It defines skb extension metadata, option construction state, scheduler/path-manager operation tables, address/removal lists, and stubs for builds without MPTCP.

## Important APIs and Data Structures
Key structures include `mptcp_ext` for DSS mapping and checksum flags on skbs; `mptcp_rm_list`, `mptcp_addr_info`, and `mptcp_out_options` for option generation; `mptcp_sched_ops` and `mptcp_pm_ops` for pluggable scheduling and path management. APIs cover initialization, MPTCP socket/request detection, option sizing/writing/parsing for SYN/SYNACK/established packets, diag info, skb extension move/copy/collapse checks, cookie request allocation, reset option extraction, and active blackhole detection.

## Control Flow
TCP paths ask MPTCP helpers whether a socket or request is MPTCP, reserve and write options during SYN/SYNACK/data output, parse incoming options, and attach mapping state to skbs. skb extension helpers preserve or compare DSS state during cloning/collapse. When `CONFIG_MPTCP` is off, inline stubs return false/no-op values so TCP code can compile without feature code.

## Dependencies
It depends on TCP sockets, request sockets, sk_buffs, TCP option emission, sequence numbers, netlink/diag structures, and conditional compilation around `CONFIG_MPTCP`.

## Integration Points
The header is the integration boundary between core TCP and the MPTCP implementation, including scheduler and path-manager plugins.

## Risks
Option length accounting, mapping sequence numbers, checksum flags, and skb collapse compatibility are correctness-sensitive. The stub and enabled implementations must keep identical signatures or TCP builds will diverge across configs.

## Test and Build Signals
Build signals include both `CONFIG_MPTCP=y` and disabled builds. Runtime signals include correct MP_CAPABLE/MP_JOIN/DSS option emission, accepted incoming options, stable diag output, reset option parsing, and no skb mapping corruption during coalescing.
