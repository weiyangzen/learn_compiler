# Research: sources/linux/tools/testing/selftests/bpf/progs/livepatch_trampoline.c
## Purpose
This file is a focused Linux BPF selftest source for fentry interaction with livepatch trampoline targets. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Globals/data symbols: `fentry_hit`, `fexit_hit`, `my_pid`, `BPF_PROG`.
- BPF helper/kfunc calls observed: `bpf_get_current_pid_tgid`.

## Control Flow
- Program entry is organized by SEC annotations: `fentry/cmdline_proc_show`, `fexit/cmdline_proc_show`.
- Notable functions/programs:
- `BPF_PROG [SEC("fentry/cmdline_proc_show")]`
- `BPF_PROG [SEC("fexit/cmdline_proc_show")]`

## Dependencies
- Depends on libbpf helper/SEC macros, BPF tracing program macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.

## Test/Build Signals
- Source length: 30 lines.
- SEC sections: `fentry/cmdline_proc_show`, `fexit/cmdline_proc_show`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: no.
