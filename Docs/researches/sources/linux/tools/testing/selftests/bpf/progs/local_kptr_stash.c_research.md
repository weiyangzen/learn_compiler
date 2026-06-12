# Research: sources/linux/tools/testing/selftests/bpf/progs/local_kptr_stash.c
## Purpose
This file is a focused Linux BPF selftest source for local kptr storage, stash/release paths, and referenced object exchange. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`, `"../bpf_experimental.h"`, `"../test_kmods/bpf_testmod_kfunc.h"`.
- Local/declared structs: `plain_local`, `node_data`, `bpf_rb_node`, `refcounted_node`, `bpf_refcount`, `stash`, `bpf_spin_lock`, `local_with_root`, `bpf_rb_root`, `map_value`, `prog_test_ref_kfunc`.
- BPF maps:
- `refcounted_node_stash (BPF_MAP_TYPE_ARRAY)`
- `some_nodes (BPF_MAP_TYPE_ARRAY)`
- Globals/data symbols: `stash_rb_nodes`, `stash_plain`, `stash_local_with_root`, `unstash_rb_node`, `stash_test_ref_kfunc`, `refcount_acquire_without_unstash`, `stash_refcounted_node`, `_license`.
- BPF helper/kfunc calls observed: `bpf_map_lookup_elem`, `bpf_obj_new`, `bpf_obj_drop`, `bpf_kptr_xchg`, `bpf_spin_lock`, `bpf_rbtree_add`, `bpf_spin_unlock`, `bpf_kfunc_call_test_release`, `bpf_refcount_acquire`.

## Control Flow
- Program entry is organized by SEC annotations: `.maps`, `tc`, `license`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `less`
- `create_and_stash`
- `stash_rb_nodes [SEC("tc")]`
- `stash_plain [SEC("tc")]`
- `stash_local_with_root [SEC("tc")]`
- `unstash_rb_node [SEC("tc")]`
- `stash_test_ref_kfunc [SEC("tc")]`
- `refcount_acquire_without_unstash [SEC("tc")]`
- `stash_refcounted_node [SEC("tc")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, experimental open-coded iterator or kptr helpers, BPF selftest kernel module kfunc declarations.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Userspace can populate/read the declared maps to seed inputs and assert side effects.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Depends on the selftest test module being present for test-only kfuncs or probe targets.

## Risks
- Kptr ownership is sensitive to reference release, RCU/trusted-pointer state, and atomic exchange ordering.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 285 lines.
- SEC sections: `.maps`, `tc`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
