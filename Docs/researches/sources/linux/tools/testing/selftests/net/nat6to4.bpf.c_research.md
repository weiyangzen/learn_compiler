# Research: sources/linux/tools/testing/selftests/net/nat6to4.bpf.c

## Purpose
`nat6to4.bpf.c` provides two tc classifier eBPF programs that translate selected IPv6 packets to IPv4 on ingress and selected IPv4 packets to IPv6 on egress. The code is adapted from Android CLAT-style translation logic and is used by the accompanying shell smoke test.

## Important APIs/Data Structures
The programs are declared with `SEC("schedcls/ingress6/nat_6")` and `SEC("schedcls/egress4/snat4")`. They inspect `struct __sk_buff`, Ethernet, IPv4, IPv6, and UDP headers, use `bpf_skb_change_proto()`, `bpf_csum_update()`, `bpf_redirect()`, and BPF endian helpers. Address literals are hard-coded: IPv4 `192.168.1.2` to `192.168.1.1` and IPv6 `2001:db8::1` to `2001:db8::2`.

## Control Flow
The ingress program accepts only host-directed Ethernet IPv6 frames with supported L4 protocols and IPv6 payloads small enough for IPv4. It builds a new Ethernet/IPv4 header, computes the IPv4 checksum, changes skb protocol, updates checksum state, writes headers, and redirects to ingress. The egress program validates minimal IPv4 headers, checks checksum and fragmentation constraints, rejects UDP zero checksums, builds an IPv6 header, changes skb protocol, updates checksum state, and writes Ethernet/IPv6 headers.

## Dependencies
It requires eBPF tc classifier support, libbpf headers, Linux networking UAPI headers, and verifier-compatible bounded header access. Runtime attachment is via `tc filter ... bpf object-file nat6to4.bpf.o`.

## Integration Points
`nat6to4.sh` attaches the `schedcls/egress4/snat4` section to loopback ingress in a namespace and sends UDP traffic through it. The BPF sections are reusable by tc as direct-action classifiers.

## Risks
The translation is deliberately narrow: no IPv4 options, no unknown protocols, no non-DF fragmentation handling, no UDP zero-checksum translation, and fixed test addresses. Header pointer reloads after `bpf_skb_change_proto()` are critical for verifier and runtime correctness.

## Test/Build Signals
Successful compilation produces `nat6to4.bpf.o`; successful attachment and packet send in the shell test indicate the egress path loads and executes without verifier or tc errors. Program return values are `TC_ACT_OK`, `TC_ACT_SHOT`, or redirect behavior rather than printed diagnostics.
