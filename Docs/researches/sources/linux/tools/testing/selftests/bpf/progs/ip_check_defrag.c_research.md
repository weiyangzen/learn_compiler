# Research: sources/linux/tools/testing/selftests/bpf/progs/ip_check_defrag.c
## Purpose
This file is a focused Linux BPF selftest source for netfilter packet defragmentation behavior for IPv4 and IPv6 fragments. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `"bpf_tracing_net.h"`.
- Key macros/constants: `NF_DROP			0`, `NF_ACCEPT		1`, `ETH_P_IP		0x0800`, `ETH_P_IPV6		0x86DD`, `IP_MF			0x2000`, `IP_OFFSET		0x1FFF`, `NEXTHDR_FRAGMENT	44`.
- Local/declared structs: `bpf_dynptr`, `iphdr`, `ipv6hdr`, `__sk_buff`.
- Globals/data symbols: `shootdowns`, `defrag`, `_license`.
- BPF helper/kfunc calls observed: `bpf_ntohs`, `bpf_dynptr_from_skb`, `bpf_dynptr_slice`.

## Control Flow
- Program entry is organized by SEC annotations: `netfilter`, `license`.
- Notable functions/programs:
- `is_frag_v4`
- `is_frag_v6`
- `handle_v4`
- `handle_v6`
- `defrag [SEC("netfilter")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, network tracing type shims.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Main risk is silent drift between this object and the userspace selftest expectations that load it.

## Test/Build Signals
- Source length: 99 lines.
- SEC sections: `netfilter`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
