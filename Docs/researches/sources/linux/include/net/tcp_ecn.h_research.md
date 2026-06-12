# Research: sources/linux/include/net/tcp_ecn.h

## Purpose
This header implements TCP ECN negotiation helpers for classic RFC3168 ECN and Accurate ECN. It centralizes SYN/SYN-ACK/third-ACK flag handling, ECN counter maintenance, AccECN option validation, fallback failure tracking, CWR handling, and congestion-control-driven ECT marking decisions.

## Important APIs/Data Structures
- `enum tcp_ecn_mode` describes the configured inbound/outbound negotiation target, from no ECN through classic ECN to Accurate ECN.
- `enum tcp_accecn_option` controls how aggressively AccECN options are emitted after negotiation.
- `tcp_ecn_send_syn()`, `tcp_ecn_send_synack()`, `tcp_ecn_rcv_syn()`, `tcp_ecn_rcv_synack()`, and `tcp_accecn_third_ack()` model handshake negotiation.
- `tcp_ecn_received_counters()` and `tcp_ecn_received_counters_payload()` update per-connection CE and byte counters.
- Mapping helpers translate between IP ECN fields, TCP ACE flags, and AccECN option fields.

## Control Flow
Active open starts in `tcp_ecn_send_syn()`, which reads `sysctl_tcp_ecn`, congestion-control requirements, BPF congestion-control requirements, and route ECN hints before setting ECE/CWR/AE and pending mode. Passive open uses `tcp_ecn_rcv_syn()` to accept AccECN or downgrade to classic ECN, then `tcp_ecn_send_synack()` and `tcp_ecn_make_synack()` echo the SYN ECN codepoint. ACK processing validates reflected ACE values, initializes counters, records failures for fallback, and updates pending ACK demand when ECN edges or CE marks are seen.

## Dependencies
The header depends on TCP socket state from `struct tcp_sock`, skb TCP/IP metadata, `inet_connection_sock` ACK scheduling, ECN constants from `inet_ecn.h`, congestion-control helpers from TCP core headers, unaligned big-endian loads, bitfield helpers, and per-net IPv4 sysctls.

## Integration Points
It is included by TCP input/output paths, SYN cookie handling, TCP option parsing, congestion control, and ACK generation. It also touches IP TOS/ECN transmit state through `__INET_ECN_xmit()` and informs user-visible behavior via ECN fallback sysctls.

## Risks
Handshake mode transitions are subtle: invalid ACE transitions, middlebox option zeroing, SYN/SYN-ACK retransmission, and fallback interact with per-socket flags. The 24-bit AccECN byte counters use wraparound and sign extension, so off-by-one or field-order mistakes can corrupt delivered/received accounting. Comments contain typos, but more importantly the header assumes TCP flag layout and `INET_ECN_*` numeric values through build assertions.

## Test/Build Signals
Build coverage should compile both classic ECN and AccECN users. Runtime signals include SYN negotiation matrix tests, ECN fallback after invalid transitions, CE counter increments on GSO and non-GSO packets, AccECN option zeroing detection, CWR demand/withdraw behavior, and retransmitted SYN-ACK ACE clearing.
