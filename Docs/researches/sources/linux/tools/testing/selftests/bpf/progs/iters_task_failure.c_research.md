# Research: sources/linux/tools/testing/selftests/bpf/progs/iters_task_failure.c
## Purpose
This file is a focused Linux BPF selftest source for negative tests for task/CSS iterator RCU and program-type restrictions. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`, `"bpf_experimental.h"`.
- Local/declared structs: `cgroup`, `task_struct`, `cgroup_subsys_state`.
- Globals/data symbols: `_license`, `BPF_PROG`.
- Kfunc/ksym externs:
- `bpf_cgroup_release(struct cgroup *p) __ksym`
- `bpf_rcu_read_lock(void) __ksym`
- `bpf_rcu_read_unlock(void) __ksym`
- BPF helper/kfunc calls observed: `bpf_cgroup_from_id`, `bpf_cgroup_release`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_for_each`, `bpf_get_current_cgroup_id`.

## Control Flow
- Program entry is organized by SEC annotations: `license`.
- Iterator paths allocate or receive iterator state, advance with `*_next`, and rely on explicit or cleanup destruction where required.
- Notable functions/programs:
- `bpf_cgroup_release`
- `bpf_rcu_read_lock`
- `bpf_rcu_read_unlock`
- `BPF_PROG [SEC("?fentry.s/" SYS_PREFIX "sys_getpgid")]`
- `BPF_PROG [SEC("?fentry/" SYS_PREFIX "sys_getpgid")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, experimental open-coded iterator or kptr helpers, selftest verifier annotation macros.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.
- RCU critical section boundaries must continue to dominate iterator/kfunc pointer use.
- Iterator objects must remain stack-backed, initialized before next/destroy, and destroyed exactly along all verifier-visible paths.

## Test/Build Signals
- Source length: 105 lines.
- SEC sections: `license`.
- Annotation profile: negative verifier fixture with 5 expected failure annotation(s) and 0 explicit retval check(s).
- Verifier/test attributes present: `__failure`.
- Verifier log fragments encoded in source:
- `kernel func bpf_iter_task_new requires RCU critical section protection`
- `kernel func bpf_iter_css_new requires RCU critical section protection`
- `expected an RCU CS when using bpf_iter_task_next`
- `expected an RCU CS when using bpf_iter_css_next`
- `css_task_iter is only allowed in bpf_lsm, bpf_iter and sleepable progs`
- GPL license section present: yes.
