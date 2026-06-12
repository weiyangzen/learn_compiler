# Research: sources/linux/tools/testing/selftests/bpf/progs/missed_kprobe_recursion.c
## Purpose
This file is a focused Linux BPF selftest source for missed kprobe accounting under recursive kprobe and kprobe.multi paths. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"../test_kmods/bpf_testmod_kfunc.h"`.
- Globals/data symbols: `_license`, `BPF_PROG`, `test1`, `test2`, `test3`, `test4`, `test5`, `test6`.
- BPF helper/kfunc calls observed: `bpf_kfunc_common_test`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `fentry/bpf_modify_return_test`, `kprobe.multi/bpf_fentry_test1`, `kprobe/bpf_kfunc_common_test`, `kprobe.multi/bpf_kfunc_common_test`, `kprobe.session/bpf_kfunc_common_test`.
- Probe programs update counters or validate context while attachment type determines entry, return, or session semantics.
- Notable functions/programs:
- `BPF_PROG [SEC("fentry/bpf_modify_return_test")]`
- `test1 [SEC("kprobe.multi/bpf_fentry_test1")]`
- `test2 [SEC("kprobe/bpf_kfunc_common_test")]`
- `test3 [SEC("kprobe/bpf_kfunc_common_test")]`
- `test4 [SEC("kprobe/bpf_kfunc_common_test")]`
- `test5 [SEC("kprobe.multi/bpf_kfunc_common_test")]`
- `test6 [SEC("kprobe.session/bpf_kfunc_common_test")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, BPF selftest kernel module kfunc declarations.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Depends on the selftest test module being present for test-only kfuncs or probe targets.

## Risks
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.

## Test/Build Signals
- Source length: 54 lines.
- SEC sections: `license`, `fentry/bpf_modify_return_test`, `kprobe.multi/bpf_fentry_test1`, `kprobe/bpf_kfunc_common_test`, `kprobe.multi/bpf_kfunc_common_test`, `kprobe.session/bpf_kfunc_common_test`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
