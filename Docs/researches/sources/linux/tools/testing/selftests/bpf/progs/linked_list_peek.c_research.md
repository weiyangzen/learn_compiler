# Research: sources/linux/tools/testing/selftests/bpf/progs/linked_list_peek.c
## Purpose
This file is a focused Linux BPF selftest source for linked-list peek/pop semantics and node ownership without removal surprises. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`, `"bpf_experimental.h"`.
- Key macros/constants: `private(name) SEC(".data." #name) __hidden __attribute__((aligned(8)))`, `list_entry(ptr, type, member) container_of(ptr, type, member)`, `NR_NODES 16`, `TEST_FB(op, dolock)					\`, `MSG "call bpf_list_{{(front|back).+}}; R0{{(_w)?}}=ptr_or_null_node_data(id={{[0-9]+}},non_own_ref"`, `MSG "bpf_spin_lock at off=0 must be held for bpf_list_head"`.
- Local/declared structs: `node_data`, `bpf_list_node`.
- Globals/data symbols: `zero`, `list_peek`, `test_`, `_license`.
- BPF helper/kfunc calls observed: `bpf_spin_lock`, `bpf_list_front`, `bpf_spin_unlock`, `bpf_list_back`, `bpf_obj_new`, `bpf_list_push_back`, `bpf_jiffies64`.

## Control Flow
- Program entry is organized by SEC annotations: `syscall`, `license`.
- Notable functions/programs:
- `list_peek [SEC("syscall")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, experimental open-coded iterator or kptr helpers, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.

## Test/Build Signals
- Source length: 113 lines.
- SEC sections: `syscall`, `license`.
- Annotation profile: negative verifier fixture with 1 expected failure annotation(s) and 1 explicit retval check(s).
- Verifier/test attributes present: `__failure`, `__retval`, `__hidden`.
- GPL license section present: yes.
