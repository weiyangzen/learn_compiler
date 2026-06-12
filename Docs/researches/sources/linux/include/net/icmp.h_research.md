# Research: sources/linux/include/net/icmp.h

## Purpose
Declares IPv4 ICMP error conversion, send/receive entry points, statistics macros, and probe construction helpers.

## Important APIs/Data Structures
`struct icmp_err` maps ICMP errors to errno and fatality. `icmp_err_convert[]` is the conversion table. Macros increment ICMP and ICMP message SNMP counters. APIs include `__icmp_send()`, `icmp_send()`, `icmp_ndo_send()`, `icmp_rcv()`, `icmp_err()`, `icmp_init()`, `icmp_out_count()`, and `icmp_build_probe()`.

## Control Flow
Callers usually invoke `icmp_send()`, which passes the skb's IPv4 control block to `__icmp_send()`. NAT-enabled builds provide `icmp_ndo_send()` externally; otherwise the inline fallback zeroes a temporary `inet_skb_parm` and sends. Receive and error paths call `icmp_rcv()` and `icmp_err()`.

## Dependencies
Depends on Linux ICMP UAPI, `inet_sock`, SNMP stats, and IPv4 `ip.h`.

## Integration Points
Used by IPv4 input, output, forwarding, PMTU/error reporting, NAT-aware device operations, and per-network-namespace ICMP statistics.

## Risks
`icmp_send()` assumes `IPCB(skb)` is valid for the input skb. The fallback `icmp_ndo_send()` intentionally sends with an empty IPv4 control block, which differs from normal skb-derived metadata. Stats field selection must match ICMP type numbering.

## Test/Build Signals
Signals include ICMP receive/error handling, PMTU and unreachable generation, NAT and non-NAT build coverage, SNMP counter increments, and probe packet construction.
