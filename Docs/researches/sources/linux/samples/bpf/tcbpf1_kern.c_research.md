# Research: sources/linux/samples/bpf/tcbpf1_kern.c

## Purpose
- Legacy tc classifier sample demonstrating packet mutation, checksum repair, redirect, and clone-redirect helpers from BPF.

## Important APIs/Data Structures
- `set_dst_mac()`, `set_ip_tos()`, `set_tcp_ip_src()`, and `set_tcp_dest_port()` wrap `bpf_skb_store_bytes()` plus L3/L4 checksum helpers.
- `bpf_prog1()` in `SEC("classifier")` rewrites TCP packets' TOS, source IP, and destination port.
- `_redirect_xmit()` and `_redirect_recv()` call `bpf_redirect()` toward `skb->ifindex + 1`.
- `_clone_redirect_xmit()` and `_clone_redirect_recv()` call `bpf_clone_redirect()` and then drop the original.

## Control Flow
- The classifier reads the IP protocol with legacy `load_byte()` and only mutates packets when it is TCP.
- Checksum helpers are called before bytes are overwritten so IP/TCP checksums remain consistent.
- Redirect sections use section names as tc attach targets and return tc actions from the helper results.

## Dependencies
- Depends on tc `struct __sk_buff`, legacy BPF load macros from `bpf_legacy.h`, and packet UAPI headers.
- Uses GPL-only helpers, so the license section is required.

## Integration Points
- Intended to be loaded by tc as a classifier/action sample.
- The redirect examples assume neighboring ifindexes correspond to the intended peer devices.

## Risks
- Hard-coded offsets assume Ethernet + IPv4 + TCP without options or VLAN headers.
- Redirecting to `ifindex + 1` is topology-specific and unsafe outside a controlled sample.
- Packet mutation without all protocol checks can corrupt non-standard frames if attached too broadly.

## Test/Build Signals
- Build signal is successful BPF object compilation with tc sections.
- Runtime signal is observable packet field rewrites or redirects when attached with tc.
- Verifier failures usually point to offset assumptions or unavailable legacy helper macros.
