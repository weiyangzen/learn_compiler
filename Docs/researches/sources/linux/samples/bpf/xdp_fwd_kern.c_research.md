# Research: sources/linux/samples/bpf/xdp_fwd_kern.c

## Purpose
- XDP forwarding sample that parses IPv4/IPv6 packets, decrements TTL/hop-limit, and redirects according to kernel FIB lookup results.

## Important APIs/Data Structures
- `tx_port` is a devmap used for redirect targets.
- `ip_decrease_ttl()` updates IPv4 TTL and checksum.
- `xdp_fwd_flags()` performs packet parsing, calls `bpf_fib_lookup()`, rewrites MAC addresses, and redirects.
- `xdp_fwd_prog()` and `xdp_fwd_direct_prog()` expose normal and direct FIB lookup modes.

## Control Flow
- The program validates Ethernet/IP headers and skips unsupported packets.
- For IPv4 it decrements TTL; for IPv6 it decrements hop limit; then it asks the kernel FIB for the egress interface and MACs.
- Successful lookups redirect through the devmap; lookup failures pass or drop based on FIB result.

## Dependencies
- Depends on XDP, `bpf_fib_lookup()`, devmap support, and packet UAPI headers.
- Requires user space to populate `tx_port` with attached interfaces.

## Integration Points
- Loaded by `xdp_fwd_user.c`, which attaches the selected section and fills the devmap.
- Integrates with the kernel routing table through FIB helper lookup.

## Risks
- Forwarding behavior depends on host routing/neighbor state and XDP mode capabilities.
- The sample handles core Ethernet/IP cases and does not implement full router policy.

## Test/Build Signals
- Runtime signal is packets redirected out expected interfaces when routes and devmap entries exist.
- Build signal is verifier acceptance of FIB lookup and packet rewrite code.
