# Research: sources/linux/tools/testing/selftests/bpf/progs/kfree_skb.c
## Purpose
This file is a focused Linux BPF selftest source for tp_btf and fentry/fexit handling around skb freeing and Ethernet type translation. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<linux/bpf.h>`, `<stdbool.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `<bpf/bpf_tracing.h>`.
- Key macros/constants: `_(P) (__builtin_preserve_access_index(P))`.
- Local/declared structs: `callback_head`, `dev_ifalias`, `net_device`, `sk_buff`, `meta`.
- BPF maps:
- `perf_buf_map (BPF_MAP_TYPE_PERF_EVENT_ARRAY)`
- Globals/data symbols: `_license`, `BPF_PROG`.
- BPF helper/kfunc calls observed: `bpf_probe_read_kernel`, `bpf_printk`, `bpf_htons`, `bpf_skb_output`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `.maps`, `tp_btf/kfree_skb`, `fentry/eth_type_trans`, `fexit/eth_type_trans`.
- Notable functions/programs:
- `BPF_PROG [SEC("tp_btf/kfree_skb")]`
- `BPF_PROG [SEC("fentry/eth_type_trans")]`
- `BPF_PROG [SEC("fexit/eth_type_trans")]`

## Dependencies
- Depends on libbpf helper/SEC macros, BPF tracing program macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 153 lines.
- SEC sections: `license`, `.maps`, `tp_btf/kfree_skb`, `fentry/eth_type_trans`, `fexit/eth_type_trans`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
