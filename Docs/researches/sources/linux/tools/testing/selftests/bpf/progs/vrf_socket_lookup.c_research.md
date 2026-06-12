# Research: sources/linux/tools/testing/selftests/bpf/progs/vrf_socket_lookup.c

## Purpose
This BPF program tests socket lookup behavior in VRF-related selftests for both TC and XDP paths. It parses IPv4 TCP/UDP packets and records whether the kernel socket lookup found a socket.

## Important APIs/Data Structures
Global variables `lookup_status`, `test_xdp`, and `tcp_skc` are controlled by userspace. The shared `socket_lookup` routine uses `struct ethhdr`, `struct iphdr`, `struct bpf_sock_tuple`, and helpers `bpf_skc_lookup_tcp`, `bpf_sk_lookup_tcp`, `bpf_sk_lookup_udp`, and `bpf_sk_release`.

## Control Flow
Both entry points derive packet `data` and `data_end`. `tc_socket_lookup` runs only when `test_xdp` is false; `xdp_socket_lookup` runs only when `test_xdp` is true. The common parser validates Ethernet, IPv4, tuple bounds, dispatches by `iph->protocol`, clears `lookup_status`, and sets it to one only when a socket is found and released.

## Dependencies
It depends on BPF socket lookup helpers, endian helpers, Ethernet/IP headers, `TC_ACT_UNSPEC`, `XDP_PASS`, and `BPF_F_CURRENT_NETNS`.

## Integration Points
Userspace tests load either the TC or XDP program and inspect `lookup_status` after injecting packets. The `tcp_skc` global switches between full socket and TCP established/listen socket lookup helpers.

## Risks
The parser only handles plain IPv4 without VLANs or IP options beyond the tuple layout assumption. Missing `bpf_sk_release` would leak references, so the release path is critical.

## Test/Build Signals
Build should emit one TC and one XDP program. Runtime success is a deterministic `lookup_status` value that reflects socket lookup under the selected hook and helper variant.
