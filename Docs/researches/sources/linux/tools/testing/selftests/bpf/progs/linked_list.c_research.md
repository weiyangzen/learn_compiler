# Research: sources/linux/tools/testing/selftests/bpf/progs/linked_list.c
## Purpose
This file is a focused Linux BPF selftest source for positive BPF linked-list operations, node movement, locking, and map-value containers. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`, `"bpf_experimental.h"`, `"bpf_misc.h"`, `"linked_list.h"`.
- Local/declared structs: `head_nested_inner`, `bpf_spin_lock`, `bpf_list_head`, `head_nested`, `bpf_list_node`, `foo`, `bar`, `map_value`.
- Globals/data symbols: `list_push_pop`, `list_push_pop_multiple`, `list_in_list`, `test_list_push_pop`, `test_list_push_pop_multiple`, `test_list_in_list`, `map_list_push_pop`, `inner_map_list_push_pop`, `global_list_push_pop`, `global_list_push_pop_nested`, `global_list_array_push_pop`, `map_list_push_pop_multiple`, `inner_map_list_push_pop_multiple`, `global_list_push_pop_multiple`, `map_list_in_list`, `inner_map_list_in_list`, `global_list_in_list`, `_license`.
- BPF helper/kfunc calls observed: `bpf_obj_new`, `bpf_spin_lock`, `bpf_list_pop_front`, `bpf_spin_unlock`, `bpf_obj_drop`, `bpf_list_pop_back`, `bpf_list_push_front`, `bpf_list_push_back`, `bpf_map_lookup_elem`.

## Control Flow
- Program entry is organized by SEC annotations: `tc`, `license`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `list_push_pop`
- `list_push_pop_multiple`
- `list_in_list`
- `test_list_push_pop`
- `test_list_push_pop_multiple`
- `test_list_in_list`
- `map_list_push_pop [SEC("tc")]`
- `inner_map_list_push_pop [SEC("tc")]`
- `global_list_push_pop [SEC("tc")]`
- `global_list_push_pop_nested [SEC("tc")]`
- `global_list_array_push_pop [SEC("tc")]`
- `map_list_push_pop_multiple [SEC("tc")]`
- `inner_map_list_push_pop_multiple [SEC("tc")]`
- `global_list_push_pop_multiple [SEC("tc")]`
- `map_list_in_list [SEC("tc")]`
- `inner_map_list_in_list [SEC("tc")]`
- `global_list_in_list [SEC("tc")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, experimental open-coded iterator or kptr helpers, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 420 lines.
- SEC sections: `tc`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
