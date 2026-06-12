# Research: sources/linux/tools/testing/selftests/bpf/progs/map_kptr.c
## Purpose
This file is a focused Linux BPF selftest source for positive kptr storage/exchange behavior across map types and local storage maps. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `"../test_kmods/bpf_testmod_kfunc.h"`.
- Key macros/constants: `DEFINE_MAP_OF_MAP(map_type, inner_map_type, name)       \`, `WRITE_ONCE(x, val) ((*(volatile typeof(x) *) &(x)) = (val))`, `TEST(map)					\`, `TEST(map_in_map)                                \`, `TEST(map)                            \`, `TEST_PCPU(map)                                 \`.
- Local/declared structs: `map_value`, `prog_test_ref_kfunc`, `array_map`, `pcpu_array_map`, `hash_map`, `pcpu_hash_map`, `hash_malloc_map`, `pcpu_hash_malloc_map`, `lru_hash_map`, `lru_pcpu_hash_map`, `cgrp_ls_map`, `task_ls_map`, `inode_ls_map`, `sk_ls_map`, `task_struct`, `bpf_sock`.
- BPF maps:
- `name (map_type)`
- Globals/data symbols: `test_map_kptr`, `BPF_PROG`, `test_sk_map_kptr`, `test_map_in_map_kptr`, `ref`, `test_map_kptr_ref_pre`, `test_map_kptr_ref_post`, `test_map_kptr_ref1`, `test_map_kptr_ref2`, `test_map_kptr_ref3`, `num_of_refs`, `count_ref`, `test_ls_map_kptr_ref1`, `test_ls_map_kptr_ref2`, `test_ls_map_kptr_ref_del`, `_license`.
- BPF helper/kfunc calls observed: `bpf_kfunc_call_test_ref`, `bpf_kptr_xchg`, `bpf_kfunc_call_test_release`, `bpf_kfunc_call_test_acquire`, `bpf_map_lookup_elem`, `bpf_cgrp_storage_get`, `bpf_get_current_task_btf`, `bpf_task_storage_get`, `bpf_inode_storage_get`, `bpf_sk_storage_get`, `bpf_map_lookup_percpu_elem`, `bpf_map_update_elem`, `bpf_task_storage_delete`.

## Control Flow
- Program entry is organized by SEC annotations: `.maps`, `tc`, `tp_btf/cgroup_mkdir`, `lsm/inode_unlink`, `syscall`, `license`.
- LSM hooks inspect kernel hook arguments and return allow/deny status or update side-channel state for userspace assertions.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `test_kptr_unref`
- `test_kptr_ref`
- `test_kptr`
- `test_map_kptr [SEC("tc")]`
- `BPF_PROG [SEC("tp_btf/cgroup_mkdir")]`
- `BPF_PROG [SEC("lsm/inode_unlink")]`
- `test_sk_map_kptr [SEC("tc")]`
- `test_map_in_map_kptr [SEC("tc")]`
- `test_map_kptr_ref_pre`
- `test_map_kptr_ref_post`
- `test_map_kptr_ref1 [SEC("tc")]`
- `test_map_kptr_ref2 [SEC("tc")]`
- `test_map_kptr_ref3 [SEC("tc")]`
- `count_ref [SEC("syscall")]`
- `test_ls_map_kptr_ref1 [SEC("syscall")]`
- `test_ls_map_kptr_ref2 [SEC("syscall")]`
- `test_ls_map_kptr_ref_del [SEC("syscall")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, BPF selftest kernel module kfunc declarations.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Depends on the selftest test module being present for test-only kfuncs or probe targets.

## Risks
- Kptr ownership is sensitive to reference release, RCU/trusted-pointer state, and atomic exchange ordering.
- Hook return values are security policy; accidental nonzero returns can deny kernel operations during tests.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 558 lines.
- SEC sections: `.maps`, `tc`, `tp_btf/cgroup_mkdir`, `lsm/inode_unlink`, `syscall`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
