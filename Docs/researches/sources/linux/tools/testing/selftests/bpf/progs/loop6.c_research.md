# Research: sources/linux/tools/testing/selftests/bpf/progs/loop6.c
## Purpose
This file is a focused Linux BPF selftest source for bounded loop verifier behavior for compact loop selftests. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_core_read.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`.
- Key macros/constants: `VIRTIO_MAX_SGS	6`, `WORKAROUND`, `SG_MAX		10`, `SG_MAX		128`, `SG_CHAIN	0x01UL`, `SG_END		0x02UL`, `sg_is_chain(sg)		((sg)->page_link & SG_CHAIN)`, `sg_is_last(sg)		((sg)->page_link & SG_END)`, `sg_chain_ptr(sg)	\`.
- Local/declared structs: `scatterlist`.
- Globals/data symbols: `_license`, `run_once`, `result`, `BPF_KPROBE`.
- BPF helper/kfunc calls observed: `bpf_probe_read_kernel`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `kprobe/virtqueue_add_sgs`.
- Probe programs update counters or validate context while attachment type determines entry, return, or session semantics.
- Notable functions/programs:
- `BPF_KPROBE [SEC("kprobe/virtqueue_add_sgs")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.

## Test/Build Signals
- Source length: 95 lines.
- SEC sections: `license`, `kprobe/virtqueue_add_sgs`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
