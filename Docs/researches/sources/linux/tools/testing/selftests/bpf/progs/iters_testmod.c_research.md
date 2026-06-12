# Research: sources/linux/tools/testing/selftests/bpf/progs/iters_testmod.c
## Purpose
This file is a focused Linux BPF selftest source for test-module iterator/kfunc trusted, RCU, and read-only memory contracts. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `"vmlinux.h"`, `"bpf_experimental.h"`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`, `"../test_kmods/bpf_testmod_kfunc.h"`.
- Local/declared structs: `task_struct`, `bpf_iter_task_vma`, `vm_area_struct`, `bpf_iter_task`, `bpf_iter_num`.
- Globals/data symbols: `_license`, `iter_next_trusted`, `iter_next_trusted_or_null`, `iter_next_rcu`, `iter_next_rcu_or_null`, `iter_next_rcu_not_trusted`, `iter_next_ptr_mem_not_trusted`, `iter_ret_rcu_test_protected`, `iter_ret_rcu_test_type`, `iter_ret_rcu_test_protected_nostruct`, `iter_ret_rcu_test_type_nostruct`.
- BPF helper/kfunc calls observed: `bpf_get_current_task_btf`, `bpf_iter_task_vma_new`, `bpf_iter_task_vma_next`, `bpf_kfunc_trusted_vma_test`, `bpf_iter_task_vma_destroy`, `bpf_iter_task_new`, `bpf_iter_task_next`, `bpf_kfunc_rcu_task_test`, `bpf_iter_task_destroy`, `bpf_kfunc_trusted_task_test`, `bpf_iter_num_new`, `bpf_iter_num_next`, `bpf_kfunc_trusted_num_test`, `bpf_iter_num_destroy`, `bpf_kfunc_ret_rcu_test`, `bpf_rcu_read_lock`, `bpf_this_cpu_ptr`, `bpf_rcu_read_unlock`, `bpf_kfunc_ret_rcu_test_nostruct`.

## Control Flow
- Program entry is organized by SEC annotations: `license`, `raw_tp/sys_enter`.
- Iterator paths allocate or receive iterator state, advance with `*_next`, and rely on explicit or cleanup destruction where required.
- Notable functions/programs:
- `iter_next_trusted [SEC("raw_tp/sys_enter")]`
- `iter_next_trusted_or_null [SEC("raw_tp/sys_enter")]`
- `iter_next_rcu [SEC("raw_tp/sys_enter")]`
- `iter_next_rcu_or_null [SEC("raw_tp/sys_enter")]`
- `iter_next_rcu_not_trusted [SEC("raw_tp/sys_enter")]`
- `iter_next_ptr_mem_not_trusted [SEC("raw_tp/sys_enter")]`
- `iter_ret_rcu_test_protected [SEC("?fentry.s/" SYS_PREFIX "sys_getpgid")]`
- `iter_ret_rcu_test_type [SEC("?fentry.s/" SYS_PREFIX "sys_getpgid")]`
- `iter_ret_rcu_test_protected_nostruct [SEC("?fentry.s/" SYS_PREFIX "sys_getpgid")]`
- `iter_ret_rcu_test_type_nostruct [SEC("?fentry.s/" SYS_PREFIX "sys_getpgid")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, experimental open-coded iterator or kptr helpers, BPF selftest kernel module kfunc declarations, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Depends on the selftest test module being present for test-only kfuncs or probe targets.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.
- RCU critical section boundaries must continue to dominate iterator/kfunc pointer use.
- Iterator objects must remain stack-backed, initialized before next/destroy, and destroyed exactly along all verifier-visible paths.

## Test/Build Signals
- Source length: 171 lines.
- SEC sections: `license`, `raw_tp/sys_enter`.
- Annotation profile: mixed verifier fixture with 2 success annotation(s), 8 expected failure annotation(s), and 0 explicit retval check(s).
- Verifier/test attributes present: `__success`, `__failure`.
- Verifier log fragments encoded in source:
- `Possibly NULL pointer passed to trusted arg0`
- `R1 must be referenced or trusted`
- `R1 cannot write into rdonly_mem`
- `kernel func bpf_kfunc_ret_rcu_test requires RCU critical section protection`
- `R1 type=rcu_ptr_or_null_ expected=`
- `kernel func bpf_kfunc_ret_rcu_test_nostruct requires RCU critical section protection`
- `R1 type=rdonly_rcu_mem_or_null expected=`
- GPL license section present: yes.
