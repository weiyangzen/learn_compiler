# Research: sources/linux/tools/testing/selftests/drivers/net/hw/nk_forward.bpf.c

## Purpose
This eBPF program is a TC ingress classifier used by the netkit container environment. It redirects selected IPv6 packets from the physical NIC into the host-side netkit peer with `bpf_redirect_peer()`, enabling tests to route traffic from a remote endpoint into an isolated network namespace.

## Important APIs and Data Structures
The program exposes two writable `.bss` variables: `netkit_ifindex` and `ipv6_prefix`. `NetDrvContEnv` fills these through bpftool after loading the object. Packet parsing uses `struct ethhdr`, `struct ipv6hdr`, and `struct in6_addr`. The `v6_p64_equal()` helper compares the first two 32-bit words of the destination address, effectively matching the configured IPv6 prefix.

## Control Flow
`tc_redirect_peer()` starts by validating the packet protocol is IPv6 and that Ethernet and IPv6 headers fit inside `data_end`. If the packet is not IPv6 or does not match the prefix, it returns `TC_ACT_OK`. Matching traffic is redirected to `netkit_ifindex` with `bpf_redirect_peer(netkit_ifindex, 0)`.

## Dependencies
The object depends on kernel BPF headers, libbpf helper definitions, TC direct-action attachment, and a kernel that supports netkit and `bpf_redirect_peer()`. It is loaded and configured by the Python environment code, not as a standalone test.

## Integration Points
`sources/linux/tools/testing/selftests/drivers/net/lib/py/env.py` loads `nk_forward.bpf.o`, attaches it to the ingress hook of the tested NIC, discovers its `.bss` map, and writes the netkit ifindex plus IPv6 prefix. `nk_netns.py` and `nk_qlease.py` rely on the forwarding path created by this program.

## Risks
The prefix comparison only checks the first 64 bits, so the environment must ensure the selected prefix is unique enough for the test topology. Bounds checks are minimal but sufficient for Ethernet plus IPv6 headers. Misconfigured `.bss` state causes silent pass-through or redirection to the wrong peer.

## Test and Build Signals
The file must compile into `nk_forward.bpf.o` for `NetDrvContEnv` to run. Runtime success is observed indirectly through ping, queue lease, and io-uring zero-copy receive tests that require forwarded IPv6 traffic to reach the netkit namespace.
