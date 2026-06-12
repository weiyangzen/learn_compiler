# Research: sources/linux/tools/testing/selftests/bpf/progs/kprobe_write_ctx.c
## Purpose
This file is a focused Linux BPF selftest source for negative/edge handling for writes to kprobe context memory. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Globals/data symbols: `_license`, `kprobe_write_ctx`, `kprobe_multi_write_ctx`, `kprobe_dummy`, `freplace_kprobe`, `BPF_PROG`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `kprobe`, `kprobe.multi`, `?kprobe`, `?freplace`, `?fentry/bpf_fentry_test1`.
- Probe programs update counters or validate context while attachment type determines entry, return, or session semantics.
- Notable functions/programs:
- `kprobe_write_ctx [SEC("kprobe")]`
- `kprobe_multi_write_ctx [SEC("kprobe.multi")]`
- `kprobe_dummy [SEC("?kprobe")]`
- `freplace_kprobe [SEC("?freplace")]`
- `BPF_PROG [SEC("?fentry/bpf_fentry_test1")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.

## Test/Build Signals
- Source length: 41 lines.
- SEC sections: `license`, `kprobe`, `kprobe.multi`, `?kprobe`, `?freplace`, `?fentry/bpf_fentry_test1`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
