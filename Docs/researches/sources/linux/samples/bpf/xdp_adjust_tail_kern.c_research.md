# Research: sources/linux/samples/bpf/xdp_adjust_tail_kern.c

## Purpose
- XDP sample that detects oversized IPv4 packets and uses `bpf_xdp_adjust_tail()` to craft an ICMP fragmentation-needed response.

## Important APIs/Data Structures
- `max_pcktsz` is a volatile configuration value defaulting to `MAX_PCKT_SIZE`.
- `icmpcnt` is a per-CPU array counter map for generated ICMP packets.
- `count_icmp()`, `swap_mac()`, `csum_fold_helper()`, and `ipv4_csum()` support response construction.
- `send_icmp4_too_big()` rewrites Ethernet/IP/ICMP headers and adjusts packet tail size.
- `_xdp_icmp()` is the `SEC("xdp_icmp")` entry point.

## Control Flow
- The entry program parses Ethernet and IPv4 headers and passes acceptable packets.
- Oversized IPv4 packets are converted into ICMP too-big responses, counters are incremented, and `XDP_TX` sends the response out the ingress device.
- Malformed packets or tail-adjust failures are dropped.

## Dependencies
- Depends on XDP helpers, packet UAPI headers, and per-CPU array map support.
- The user program can update `max_pcktsz` through global data and read the `icmpcnt` map.

## Integration Points
- Loaded by `xdp_adjust_tail_user.c`, which attaches the program to an interface and polls counters.
- Demonstrates packet resizing in XDP before transmission.

## Risks
- Packet rewrite is tightly coupled to IPv4/Ethernet layout and not a complete ICMP implementation.
- Tail adjustment and checksum code are verifier-sensitive and can fail if bounds checks are weakened.

## Test/Build Signals
- Runtime signal is increasing ICMP counter values in the user program when oversized packets arrive.
- Build signal is verifier acceptance of tail adjustment and packet rewrite paths.
