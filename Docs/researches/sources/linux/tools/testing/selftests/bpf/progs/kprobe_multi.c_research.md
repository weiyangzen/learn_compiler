# Research: sources/linux/tools/testing/selftests/bpf/progs/kprobe_multi.c
## Purpose
This file is a focused Linux BPF selftest source for kprobe.multi and kretprobe.multi attachment accounting. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<stdbool.h>`.
- Key macros/constants: `SET(__var, __addr, __cookie) ({			\`.
- Globals/data symbols: `_license`, `pid`, `test_cookie`, `kprobe_test1_result`, `kprobe_test2_result`, `kprobe_test3_result`, `kprobe_test4_result`, `kprobe_test5_result`, `kprobe_test6_result`, `kprobe_test7_result`, `kprobe_test8_result`, `kretprobe_test1_result`, `kretprobe_test2_result`, `kretprobe_test3_result`, `kretprobe_test4_result`, `kretprobe_test5_result`, `kretprobe_test6_result`, `kretprobe_test7_result`, `kretprobe_test8_result`, `BPF_PROG` and more.
- Kfunc/ksym externs:
- `const void bpf_fentry_test1 __ksym`
- `const void bpf_fentry_test2 __ksym`
- `const void bpf_fentry_test3 __ksym`
- `const void bpf_fentry_test4 __ksym`
- `const void bpf_fentry_test5 __ksym`
- `const void bpf_fentry_test6 __ksym`
- `const void bpf_fentry_test7 __ksym`
- `const void bpf_fentry_test8 __ksym`
- `const void bpf_testmod_fentry_test1 __ksym`
- `const void bpf_testmod_fentry_test2 __ksym`
- `const void bpf_testmod_fentry_test3 __ksym`
- BPF helper/kfunc calls observed: `bpf_get_current_pid_tgid`, `bpf_get_attach_cookie`, `bpf_get_func_ip`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `fentry/bpf_modify_return_test`, `kprobe.multi/bpf_fentry_tes??`, `kretprobe.multi/bpf_fentry_test*`, `kprobe.multi`, `kretprobe.multi`.
- Probe programs update counters or validate context while attachment type determines entry, return, or session semantics.
- Notable functions/programs:
- `kprobe_multi_check`
- `BPF_PROG [SEC("fentry/bpf_modify_return_test")]`
- `test_kprobe [SEC("kprobe.multi/bpf_fentry_tes??")]`
- `test_kretprobe [SEC("kretprobe.multi/bpf_fentry_test*")]`
- `test_kprobe_manual [SEC("kprobe.multi")]`
- `test_kretprobe_manual [SEC("kretprobe.multi")]`
- `kprobe_multi_testmod_check`
- `test_kprobe_testmod [SEC("kprobe.multi")]`
- `test_kretprobe_testmod [SEC("kretprobe.multi")]`

## Dependencies
- Depends on libbpf helper/SEC macros, BPF tracing program macros.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.

## Test/Build Signals
- Source length: 162 lines.
- SEC sections: `license`, `fentry/bpf_modify_return_test`, `kprobe.multi/bpf_fentry_tes??`, `kretprobe.multi/bpf_fentry_test*`, `kprobe.multi`, `kretprobe.multi`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
