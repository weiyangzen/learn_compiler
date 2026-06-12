# Research: sources/linux/tools/testing/selftests/bpf/progs/iters_css.c
## Purpose
This file is a focused Linux BPF selftest source for cgroup subsystem-state open-coded iterators under RCU protection. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"bpf_experimental.h"`.
- Local/declared structs: `cgroup`, `task_struct`, `cgroup_subsys_state`.
- Globals/data symbols: `_license`, `root_cg_id`, `first_cg_id`, `pre_order_cnt`, `iter_css_for_each`.
- Kfunc/ksym externs:
- `bpf_cgroup_release(struct cgroup *p) __ksym`
- `bpf_rcu_read_lock(void) __ksym`
- `bpf_rcu_read_unlock(void) __ksym`
- BPF helper/kfunc calls observed: `bpf_cgroup_from_id`, `bpf_cgroup_release`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_get_current_task_btf`, `bpf_for_each`.

## Control Flow
- Program entry is organized by SEC annotations: `license`.
- Notable functions/programs:
- `bpf_cgroup_release`
- `bpf_rcu_read_lock`
- `bpf_rcu_read_unlock`
- `iter_css_for_each [SEC("fentry.s/" SYS_PREFIX "sys_getpgid")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, experimental open-coded iterator or kptr helpers, selftest verifier annotation macros.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- RCU critical section boundaries must continue to dominate iterator/kfunc pointer use.

## Test/Build Signals
- Source length: 75 lines.
- SEC sections: `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
