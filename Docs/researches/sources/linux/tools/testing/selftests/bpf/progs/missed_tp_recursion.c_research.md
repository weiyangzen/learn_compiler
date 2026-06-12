# Research: sources/linux/tools/testing/selftests/bpf/progs/missed_tp_recursion.c
## Purpose
This file is a focused Linux BPF selftest source for tracepoint recursion and missed event accounting. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Globals/data symbols: `_license`, `BPF_PROG`, `test1`, `test2`, `test3`, `test4`.
- BPF helper/kfunc calls observed: `bpf_printk`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `fentry/bpf_modify_return_test`, `kprobe/bpf_fentry_test1`, `tp/bpf_trace/bpf_trace_printk`.
- Probe programs update counters or validate context while attachment type determines entry, return, or session semantics.
- Notable functions/programs:
- `BPF_PROG [SEC("fentry/bpf_modify_return_test")]`
- `test1 [SEC("kprobe/bpf_fentry_test1")]`
- `test2 [SEC("tp/bpf_trace/bpf_trace_printk")]`
- `test3 [SEC("tp/bpf_trace/bpf_trace_printk")]`
- `test4 [SEC("tp/bpf_trace/bpf_trace_printk")]`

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
- SEC sections: `license`, `fentry/bpf_modify_return_test`, `kprobe/bpf_fentry_test1`, `tp/bpf_trace/bpf_trace_printk`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
