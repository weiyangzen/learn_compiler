# Research: sources/linux/samples/bpf/tc_l2_redirect_kern.c

## Purpose
- tc classifier BPF object that recognizes VIP packets, adds tunnel metadata for IPIP or IPv6 tunnels, redirects packets to a configured tunnel interface, and drops non-tunneled VIP traffic at the service namespace edge.

## Important APIs/Data Structures
- `struct bpf_elf_map tun_iface` is a globally pinned one-element array storing the tunnel ifindex to redirect to.
- `struct eth_hdr` is a verifier-friendly Ethernet header copy used for packet parsing.
- `is_vip_addr()` matches IPv4 `10.10.1.0/24` and IPv6 `2401:face::/64`-style prefixes by protocol.
- `_l2_to_iptun_ingress_forward()` handles decapsulated IPIP/IP6 tunnel traffic and redirects to ingress.
- `_l2_to_iptun_ingress_redirect()` and `_l2_to_ip6tun_ingress_redirect()` set `struct bpf_tunnel_key` and redirect VIP packets.
- `_drop_non_tun_vip()` drops direct VIP packets that did not arrive through the tunnel path.

## Control Flow
- Each tc section bounds-checks Ethernet and IP headers before reading packet fields.
- Forwarding looks up `tun_iface`, verifies encapsulation protocol, logs with `bpf_trace_printk()`, and calls `bpf_redirect(..., BPF_F_INGRESS)`.
- Redirect programs filter to configured VIP destinations, fill IPv4 or IPv6 tunnel key fields, call `bpf_skb_set_tunnel_key()`, then redirect to the tunnel ifindex.
- The drop program accepts non-VIP packets and returns `TC_ACT_SHOT` only for direct VIP destinations.

## Dependencies
- Uses tc classifier context `struct __sk_buff`, packet UAPI headers, `bpf_map_lookup_elem()`, `bpf_skb_set_tunnel_key()`, and `bpf_redirect()`.
- Depends on the user helper or script updating the pinned `tun_iface` map before redirect paths are exercised.
- Requires tunnel devices that consume BPF tunnel metadata on the selected interface.

## Integration Points
- Loaded by `tc_l2_redirect.sh` with tc `clsact` filters on host and namespace veth devices.
- The pinned map is updated by `tc_l2_redirect_user.c` through `/sys/fs/bpf/tc/globals/tun_iface`.
- The section names are command-line ABI for the shell harness and must stay aligned with `tc filter ... sec <name>` calls.

## Risks
- Hard-coded VIP prefixes and remote tunnel endpoints make this a sample, not a reusable policy object.
- Verifier safety depends on keeping packet pointer bounds checks immediately before header accesses.
- `bpf_trace_printk()` is debugging-oriented and can be noisy or rate-limited on production kernels.

## Test/Build Signals
- Build signal is BPF object compilation with GPL license and tc section names preserved.
- Runtime signal is successful ping through `tc_l2_redirect.sh` plus optional trace output showing redirects and forwards.
- Map update failure or missing tunnel ifindex results in packets passing instead of redirecting.
