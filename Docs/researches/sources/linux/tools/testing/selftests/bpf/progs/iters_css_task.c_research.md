# Research: sources/linux/tools/testing/selftests/bpf/progs/iters_css_task.c
## Purpose
This file is a focused Linux BPF selftest source for cgroup CSS task iteration from LSM, iterator, and sleepable fentry contexts. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<errno.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"bpf_experimental.h"`.
- Local/declared structs: `cgroup`, `task_struct`, `cgroup_subsys_state`, `seq_file`.
- Globals/data symbols: `_license`, `css_task_cnt`, `cg_id`, `BPF_PROG`, `cgroup_id_printer`.
- Kfunc/ksym externs:
- `bpf_cgroup_release(struct cgroup *p) __ksym`
- BPF helper/kfunc calls observed: `bpf_cgroup_acquire`, `bpf_cgroup_from_id`, `bpf_cgroup_release`, `bpf_get_current_task_btf`, `bpf_for_each`, `bpf_get_current_cgroup_id`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `lsm/file_mprotect`, `?iter/cgroup`.
- Iterator paths allocate or receive iterator state, advance with `*_next`, and rely on explicit or cleanup destruction where required.
- LSM hooks inspect kernel hook arguments and return allow/deny status or update side-channel state for userspace assertions.
- Notable functions/programs:
- `bpf_cgroup_release`
- `BPF_PROG [SEC("lsm/file_mprotect")]`
- `cgroup_id_printer [SEC("?iter/cgroup")]`
- `BPF_PROG [SEC("?fentry.s/" SYS_PREFIX "sys_getpgid")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, experimental open-coded iterator or kptr helpers, selftest verifier annotation macros.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- Iterator objects must remain stack-backed, initialized before next/destroy, and destroyed exactly along all verifier-visible paths.
- Hook return values are security policy; accidental nonzero returns can deny kernel operations during tests.

## Test/Build Signals
- Source length: 102 lines.
- SEC sections: `license`, `lsm/file_mprotect`, `?iter/cgroup`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
