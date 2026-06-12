# Research: sources/linux/tools/testing/selftests/bpf/progs/local_storage_rcu_tasks_trace_bench.c
## Purpose
This file is a focused Linux BPF selftest source for RCU Tasks Trace behavior for local storage benchmarking. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`.
- Local/declared structs: `task_struct`.
- BPF maps:
- `task_storage (BPF_MAP_TYPE_TASK_STORAGE)`
- Globals/data symbols: `hits`, `gp_hits`, `gp_times`, `current_gp_start`, `unexpected`, `postgp_seen`, `get_local`, `pregp_step`, `postgp`, `_license`.
- BPF helper/kfunc calls observed: `bpf_get_current_task_btf`, `bpf_task_storage_get`, `bpf_task_storage_delete`, `bpf_ktime_get_ns`.

## Control Flow
- Program entry is organized by SEC annotations: `.maps`, `fentry/rcu_tasks_trace_pregp_step`, `fentry/rcu_tasks_trace_postgp`, `license`.
- Notable functions/programs:
- `get_local [SEC("fentry/" SYS_PREFIX "sys_getpgid")]`
- `pregp_step [SEC("fentry/rcu_tasks_trace_pregp_step")]`
- `postgp [SEC("fentry/rcu_tasks_trace_postgp")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 67 lines.
- SEC sections: `.maps`, `fentry/rcu_tasks_trace_pregp_step`, `fentry/rcu_tasks_trace_postgp`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
