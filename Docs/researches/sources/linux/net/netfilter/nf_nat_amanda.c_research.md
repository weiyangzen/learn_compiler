# Research: sources/linux/net/netfilter/nf_nat_amanda.c

## Purpose
`nf_nat_amanda.c` provides the NAT helper hook for the Amanda backup protocol, rewriting advertised data ports in UDP control payloads and creating expectations that follow the master NAT mapping.

## Important APIs/data structures
- `nat_helper_amanda` registers as an `nf_conntrack_nat_helper` named `amanda`.
- `help()` is installed into `nf_nat_amanda_hook`.
- `nf_nat_exp_find_port()` reserves an available expected TCP port.
- `nf_nat_mangle_udp_packet()` rewrites the control payload and recalculates checksums.

## Control flow
The helper saves the originally expected TCP destination port, marks the expectation as original direction, and sets `exp->expectfn = nf_nat_follow_master`. It then tries to reserve the same port or another available port. On success it replaces the matched decimal port text in the UDP payload. On mangling failure it logs, removes the expectation, and drops the packet.

## Dependencies
The file depends on conntrack helper/expectation APIs, Amanda conntrack hook declarations, and generic NAT helper payload mangling.

## Integration points
The Amanda conntrack helper calls `nf_nat_amanda_hook` when it finds a control payload requiring NAT assistance. Module init registers the NAT helper and publishes the hook under RCU; module exit unregisters and clears it.

## Risks
Payload replacement can change packet length and fail if skb expansion or checksum recalculation fails. A reserved expectation must be unregistered if payload mangling fails or the control plane would advertise an unusable port. The hook pointer must be cleared and synchronized on unload.

## Test/build signals
Build coverage requires Amanda conntrack helper support and NAT helper APIs. Runtime validation should exercise Amanda control messages through NAT, expectation creation, alternate port selection when the original port is busy, and module unload with no stale hook pointer.
