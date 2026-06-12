# Research: sources/linux/tools/testing/selftests/bpf/progs/kprobe_multi_empty.c
## Purpose
This file is a focused Linux BPF selftest source for empty kprobe_multi attachment shape. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Globals/data symbols: `_license`, `test_kprobe_empty`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `kprobe.multi/`.
- Probe programs update counters or validate context while attachment type determines entry, return, or session semantics.
- Notable functions/programs:
- `test_kprobe_empty [SEC("kprobe.multi/")]`

## Dependencies
- Depends on libbpf helper/SEC macros, BPF tracing program macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.

## Test/Build Signals
- Source length: 12 lines.
- SEC sections: `license`, `kprobe.multi/`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
