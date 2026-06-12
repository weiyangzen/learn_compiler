# Research: sources/linux/include/net/inet_ecn.h

## Purpose
Defines Explicit Congestion Notification helpers for IPv4, IPv6, sockets, skb protocol dispatch, encapsulation, and decapsulation.

## Important APIs/Data Structures
Constants define Not-ECT, ECT(1), ECT(0), CE, and the ECN mask. Helpers test ECN state, set socket transmit ECN bits, clear ECN, set CE or ECT(1) in IPv4/IPv6 headers while preserving checksums, copy DSCP without ECN, read skb DS field, and apply RFC 6040 decapsulation behavior.

## Control Flow
Transmit paths call ECN xmit/dontxmit helpers to set socket TOS/TClass bits. Congestion marking calls `INET_ECN_set_ce()` or protocol-specific helpers. Tunnel encapsulation copies inner ECN into outer headers with special CE handling. Tunnel decapsulation evaluates outer and inner ECN combinations, optionally marks the inner skb CE or ECT(1), logs broken combinations, or drops invalid CE-over-Not-ECT cases.

## Dependencies
Depends on IP/skb/VLAN headers, `inet_sock`, DS field helpers, and checksum helpers.

## Integration Points
Used by TCP ECN, tunnel encap/decap, qdisc congestion marking, IPv4/IPv6 header mutation, and skb checksum maintenance.

## Risks
IPv4 CE/ECT changes must update the IP header checksum; IPv6 changes must update `skb->csum` for CHECKSUM_COMPLETE. Decapsulation returns three states, so callers must distinguish success, log-worthy anomaly, and drop. ECN bits share the low DS field bits with DSCP storage decisions.

## Test/Build Signals
Signals include ECN-enabled TCP transmission, qdisc CE marking, tunnel RFC 6040 matrix tests, CHECKSUM_COMPLETE correctness after IPv6 marking, and DSCP copy preserving ECN policy.
