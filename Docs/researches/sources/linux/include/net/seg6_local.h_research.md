# Research: sources/linux/include/net/seg6_local.h

## Purpose
This header declares SR-IPv6 local-action support hooks and per-CPU BPF SRH state.

## Important APIs/data structures
- `seg6_lookup_nexthop()` performs SRv6 nexthop lookup for a packet, optional next-hop address, and table id.
- `seg6_bpf_has_valid_srh()` checks whether a BPF context has a valid SRH.
- `struct seg6_bpf_srh_state` stores a local lock, current SRH pointer, header length, and validity flag.
- `DECLARE_PER_CPU(seg6_bpf_srh_states)` exposes per-CPU SRH state.

## Control flow
Local SRv6 actions and BPF helpers use per-CPU state to make a parsed SRH available safely during packet processing. The validity flag gates whether BPF code can operate on the SRH, while `local_lock_t` protects per-CPU state in bottom-half contexts.

## Dependencies
The header depends on percpu support, network and IPv6 headers, `sk_buff`, `in6_addr`, `ipv6_sr_hdr`, and local locks.

## Integration points
It integrates SRv6 local processing with BPF SRH manipulation and nexthop lookup. `seg6.h` declares local init/exit functions that correspond to this local-action subsystem.

## Risks
Per-CPU SRH pointers are only valid during the protected packet-processing window. Missing lock discipline or stale validity state could expose invalid packet memory to BPF helpers.

## Test/build signals
Runtime signals include SRv6 local actions, BPF programs that inspect or edit SRHs, valid/invalid SRH detection, and nexthop lookup with table ids.
