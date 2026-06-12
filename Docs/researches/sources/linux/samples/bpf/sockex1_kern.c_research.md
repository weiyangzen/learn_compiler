# Research: sources/linux/samples/bpf/sockex1_kern.c

## Purpose
Socket-filter BPF program that totals outgoing packet bytes by IPv4 protocol.

## Important APIs/Data Structures
Defines array map `my_map` with 256 entries and entry `bpf_prog1` in section `socket1`.

## Control Flow
The program reads `ip->protocol` via legacy `load_byte`, ignores non-outgoing packets, looks up the protocol bucket, and atomically adds `skb->len`.

## Dependencies
Depends on packet socket context, `bpf_legacy.h`, Ethernet/IP header offsets, and BPF array map helpers.

## Integration Points
Loaded by `sockex1_user.c` and attached as a socket filter.

## Risks
Assumes packets have an IPv4 header at `ETH_HLEN`; non-IP outgoing packets can index arbitrary byte values. Only outgoing packets are counted.

## Test/Build Signals
Counters in `sockex1_user` should show ICMP bytes after loopback ping.
