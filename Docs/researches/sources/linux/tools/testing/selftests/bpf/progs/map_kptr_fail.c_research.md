# Research: sources/linux/tools/testing/selftests/bpf/progs/map_kptr_fail.c
## Purpose
This file is a focused Linux BPF selftest source for negative kptr verifier coverage for access size, offsets, ownership, and helpers. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`, `"bpf_misc.h"`, `"../test_kmods/bpf_testmod_kfunc.h"`.
- Local/declared structs: `map_value`, `prog_test_ref_kfunc`, `prog_test_member`, `array_map`.
- Globals/data symbols: `size_not_bpf_dw`, `non_const_var_off`, `non_const_var_off_kptr_xchg`, `misaligned_access_write`, `misaligned_access_read`, `reject_var_off_store`, `reject_bad_type_match`, `marked_as_untrusted_or_null`, `correct_btf_id_check_size`, `inherit_untrusted_on_walk`, `reject_kptr_xchg_on_unref`, `mark_ref_as_untrusted_or_null`, `reject_untrusted_store_to_ref`, `reject_untrusted_xchg`, `reject_bad_type_xchg`, `reject_member_of_ref_xchg`, `reject_indirect_helper_access`, `write_func`, `reject_indirect_global_func_access`, `kptr_xchg_ref_state` and more.
- BPF helper/kfunc calls observed: `bpf_map_lookup_elem`, `bpf_kptr_xchg`, `bpf_this_cpu_ptr`, `bpf_core_type_size`, `bpf_kfunc_call_test_acquire`, `bpf_get_current_comm`, `bpf_kfunc_call_test_release`.

## Control Flow
- Program entry is organized by SEC annotations: `.maps`, `?tc`, `?syscall`, `license`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `size_not_bpf_dw [SEC("?tc")]`
- `non_const_var_off [SEC("?tc")]`
- `non_const_var_off_kptr_xchg [SEC("?tc")]`
- `misaligned_access_write [SEC("?tc")]`
- `misaligned_access_read [SEC("?tc")]`
- `reject_var_off_store [SEC("?tc")]`
- `reject_bad_type_match [SEC("?tc")]`
- `marked_as_untrusted_or_null [SEC("?tc")]`
- `correct_btf_id_check_size [SEC("?tc")]`
- `inherit_untrusted_on_walk [SEC("?tc")]`
- `reject_kptr_xchg_on_unref [SEC("?tc")]`
- `mark_ref_as_untrusted_or_null [SEC("?tc")]`
- `reject_untrusted_store_to_ref [SEC("?tc")]`
- `reject_untrusted_xchg [SEC("?tc")]`
- `reject_bad_type_xchg [SEC("?tc")]`
- `reject_member_of_ref_xchg [SEC("?tc")]`
- `reject_indirect_helper_access [SEC("?syscall")]`
- `write_func`
- `reject_indirect_global_func_access [SEC("?tc")]`
- `kptr_xchg_ref_state [SEC("?tc")]`
- `kptr_xchg_possibly_null [SEC("?tc")]`
- `reject_scalar_store_to_kptr [SEC("?tc")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF tracing program macros, BPF selftest kernel module kfunc declarations, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Depends on the selftest test module being present for test-only kfuncs or probe targets.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.
- Kptr ownership is sensitive to reference release, RCU/trusted-pointer state, and atomic exchange ordering.
- Map value layout and BTF annotations are part of the ABI observed by verifier and userspace tests.

## Test/Build Signals
- Source length: 403 lines.
- SEC sections: `.maps`, `?tc`, `?syscall`, `license`.
- Annotation profile: negative verifier fixture with 21 expected failure annotation(s) and 0 explicit retval check(s).
- Verifier/test attributes present: `__failure`.
- Verifier log fragments encoded in source:
- `kptr access size must be BPF_DW`
- `kptr access cannot have variable offset`
- `R1 doesn't have constant offset. kptr has to be`
- `kptr access misaligned expected=8 off=7`
- `kptr access misaligned expected=8 off=1`
- `variable untrusted_ptr_ access var_off=(0x0; 0x1e0)`
- `invalid kptr access, R1 type=untrusted_ptr_prog_test_ref_kfunc`
- `R1 type=untrusted_ptr_or_null_ expected=percpu_ptr_`
- `access beyond struct prog_test_ref_kfunc at off 32 size 4`
- `R1 type=untrusted_ptr_ expected=percpu_ptr_`
- `off=8 kptr isn't referenced kptr`
- `R1 type=rcu_ptr_or_null_ expected=percpu_ptr_`
- Additional entries omitted from this compact report: 8.
- GPL license section present: yes.
