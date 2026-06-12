# Research: sources/linux/tools/testing/selftests/bpf/progs/metadata_unused.c
## Purpose
This file is a focused Linux BPF selftest source for object metadata preservation when metadata is declared but not used by code. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`.
- Globals/data symbols: `bpf_metadata_a`, `bpf_metadata_b`, `prog`, `_license`.

## Control Flow
- Program entry is organized by SEC annotations: `.rodata`, `cgroup_skb/egress`, `license`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `prog [SEC("cgroup_skb/egress")]`

## Dependencies
- Depends on libbpf helper/SEC macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Main risk is silent drift between this object and the userspace selftest expectations that load it.

## Test/Build Signals
- Source length: 15 lines.
- SEC sections: `.rodata`, `cgroup_skb/egress`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
