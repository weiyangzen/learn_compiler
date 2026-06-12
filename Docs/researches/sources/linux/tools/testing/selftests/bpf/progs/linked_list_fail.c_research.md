# Research: sources/linux/tools/testing/selftests/bpf/progs/linked_list_fail.c
## Purpose
This file is a focused Linux BPF selftest source for negative verifier coverage for BPF linked-list ownership and locking rules. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`, `"bpf_experimental.h"`, `"linked_list.h"`.
- Key macros/constants: `INIT                                                  \`, `CHECK(test, op, hexpr)                              \`, `CHECK(test, op, hexpr, nexpr)					\`, `CHECK(test, op, lexpr, hexpr)                       \`, `CHECK_OP(op)                                           \`, `CHECK(test, op, lexpr, hexpr, nexpr)				\`, `CHECK_OP(op)							\`.
- Local/declared structs: `map_value`, `foo`, `bar`, `test1`, `test2`, `bpf_list_head`, `bpf_spin_lock`, `bpf_list_node`.
- Globals/data symbols: `map_compat_kprobe`, `map_compat_kretprobe`, `map_compat_tp`, `map_compat_perf`, `map_compat_raw_tp`, `map_compat_raw_tp_w`, `obj_type_id_oor`, `obj_new_no_composite`, `obj_new_no_struct`, `obj_drop_non_zero_off`, `new_null_ret`, `obj_new_acq`, `use_after_drop`, `ptr_walk_scalar`, `direct_read_lock`, `direct_write_lock`, `direct_read_head`, `direct_write_head`, `direct_read_node`, `direct_write_node` and more.
- BPF helper/kfunc calls observed: `bpf_map_lookup_elem`, `bpf_obj_new`, `bpf_obj_drop`, `bpf_spin_lock`, `bpf_list_push_front`, `bpf_obj_new_impl`, `bpf_core_type_id_local`, `bpf_this_cpu_ptr`, `bpf_list_push_back`, `bpf_spin_unlock`.

## Control Flow
- Program entry is organized by SEC annotations: `?tc`, `?kprobe/xyz`, `?kretprobe/xyz`, `?tracepoint/xyz`, `?perf_event`, `?raw_tp/xyz`, `?raw_tp.w/xyz`, `license`.
- Probe programs update counters or validate context while attachment type determines entry, return, or session semantics.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `map_compat_kprobe [SEC("?tc")							\, SEC("?kprobe/xyz")]`
- `map_compat_kretprobe [SEC("?kretprobe/xyz")]`
- `map_compat_tp [SEC("?tracepoint/xyz")]`
- `map_compat_perf [SEC("?perf_event")]`
- `map_compat_raw_tp [SEC("?raw_tp/xyz")]`
- `map_compat_raw_tp_w [SEC("?raw_tp.w/xyz")]`
- `obj_type_id_oor [SEC("?tc")]`
- `obj_new_no_composite [SEC("?tc")]`
- `obj_new_no_struct [SEC("?tc")]`
- `obj_drop_non_zero_off [SEC("?tc")]`
- `new_null_ret [SEC("?tc")]`
- `obj_new_acq [SEC("?tc")]`
- `use_after_drop [SEC("?tc")]`
- `ptr_walk_scalar [SEC("?tc")]`
- `direct_read_lock [SEC("?tc")]`
- `direct_write_lock [SEC("?tc")]`
- `direct_read_head [SEC("?tc")]`
- `direct_write_head [SEC("?tc")]`
- `direct_read_node [SEC("?tc")]`
- `direct_write_node [SEC("?tc")]`
- `use_after_unlock`
- `use_after_unlock_push_front [SEC("?tc")]`
- `use_after_unlock_push_back [SEC("?tc")]`
- `list_double_add`
- `double_push_front [SEC("?tc")]`
- `double_push_back [SEC("?tc")]`
- `no_node_value_type [SEC("?tc")]`
- `incorrect_value_type [SEC("?tc")]`
- `incorrect_node_var_off [SEC("?tc")]`
- `incorrect_node_off1 [SEC("?tc")]`
- Additional entries omitted from this compact report: 9.

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, experimental open-coded iterator or kptr helpers.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.

## Risks
- Attachment targets are kernel-symbol dependent and may require matching BTF/kallsyms availability.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 611 lines.
- SEC sections: `?tc`, `?kprobe/xyz`, `?kretprobe/xyz`, `?tracepoint/xyz`, `?perf_event`, `?raw_tp/xyz`, `?raw_tp.w/xyz`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
