# Research: sources/linux/tools/testing/selftests/bpf/progs/kprobe_multi_session.c
## Purpose
This file is a focused Linux BPF selftest source for kprobe session entry/return accounting. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<stdbool.h>`, `"bpf_kfuncs.h"`, `"bpf_misc.h"`.
- Globals/data symbols: `_license`, `pid`, `kprobe_session_result`, `BPF_PROG`, `test_kprobe`, `test_kprobe_syms`.
- Kfunc/ksym externs:
- `const void bpf_fentry_test1 __ksym`
- `const void bpf_fentry_test2 __ksym`
- `const void bpf_fentry_test3 __ksym`
- `const void bpf_fentry_test4 __ksym`
- `const void bpf_fentry_test5 __ksym`
- `const void bpf_fentry_test6 __ksym`
- `const void bpf_fentry_test7 __ksym`
- `const void bpf_fentry_test8 __ksym`
- BPF helper/kfunc calls observed: `bpf_get_current_pid_tgid`, `bpf_get_func_ip`, `bpf_program__attach_kprobe_multi_opts`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `fentry/bpf_modify_return_test`, `kprobe.session/bpf_fentry_test*`, `kprobe.session/bpf_fentry_test1`.
- Probe programs update counters or validate context while attachment type determines entry, return, or session semantics.
- Notable functions/programs:
- `session_check`
- `BPF_PROG [SEC("fentry/bpf_modify_return_test")]`
- `test_kprobe [SEC("kprobe.session/bpf_fentry_test*")]`
- `test_kprobe_syms [SEC("kprobe.session/bpf_fentry_test1")]`

## Dependencies
- Depends on libbpf helper/SEC macros, BPF tracing program macros, selftest verifier annotation macros.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.

## Test/Build Signals
- Source length: 88 lines.
- SEC sections: `license`, `fentry/bpf_modify_return_test`, `kprobe.session/bpf_fentry_test*`, `kprobe.session/bpf_fentry_test1`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
