# Research: sources/linux/tools/testing/selftests/bpf/progs/mem_rdonly_untrusted.c
## Purpose
This file is a focused Linux BPF selftest source for read-only untrusted memory classification and verifier write rejection. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_core_read.h>`, `"bpf_misc.h"`, `"../test_kmods/bpf_testmod_kfunc.h"`.
- Local/declared structs: `task_struct`, `nameidata`.
- Globals/data symbols: `btf_id_to_ptr_mem`, `ldx_is_ok_bad_addr`, `ldx_is_ok_good_addr`, `offset_not_tracked`, `stx_not_ok`, `atomic_not_ok`, `atomic_rmw_not_ok`, `kfunc_param_not_ok`, `helper_param_not_ok`, `mixed_mem_type`, `global`, `diff_size_access`, `misaligned_access`, `null_check`, `_license`.
- BPF helper/kfunc calls observed: `bpf_get_current_task_btf`, `bpf_core_field_offset`, `bpf_core_enum_value_exists`, `bpf_rdonly_cast`, `bpf_for`, `bpf_kfunc_trusted_num_test`, `bpf_copy_from_user`, `bpf_get_prandom_u32`, `bpf_core_type_id_kernel`.

## Control Flow
- Program entry is organized by SEC annotations: `tp_btf/sys_enter`, `socket`, `license`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `btf_id_to_ptr_mem [SEC("tp_btf/sys_enter")]`
- `ldx_is_ok_bad_addr [SEC("socket")]`
- `ldx_is_ok_good_addr [SEC("socket")]`
- `offset_not_tracked [SEC("socket")]`
- `stx_not_ok [SEC("socket")]`
- `atomic_not_ok [SEC("socket")]`
- `atomic_rmw_not_ok [SEC("socket")]`
- `kfunc_param_not_ok [SEC("socket")]`
- `helper_param_not_ok [SEC("?fentry.s/" SYS_PREFIX "sys_getpgid")]`
- `mixed_mem_type [SEC("socket")]`
- `diff_size_access [SEC("socket")]`
- `misaligned_access [SEC("socket")]`
- `null_check [SEC("socket")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, BPF selftest kernel module kfunc declarations, selftest verifier annotation macros.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Depends on the selftest test module being present for test-only kfuncs or probe targets.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.

## Test/Build Signals
- Source length: 229 lines.
- SEC sections: `tp_btf/sys_enter`, `socket`, `license`.
- Annotation profile: mixed verifier fixture with 6 success annotation(s), 5 expected failure annotation(s), and 6 explicit retval check(s).
- Verifier/test attributes present: `__success`, `__failure`, `__retval`, `__log_level`, `__weak`.
- Verifier log fragments encoded in source:
- `r8 = *(u64 *)(r7 +0)          ; R7=ptr_nameidata(imm={{[0-9]+}}) R8=rdonly_untrusted_mem(sz=0)`
- `r9 = *(u8 *)(r8 +0)           ; R8=rdonly_untrusted_mem(sz=0) R9=scalar`
- `cannot write into rdonly_untrusted_mem`
- `invalid access to memory, mem_size=0 off=0 size=4`
- `R1 min value is outside of the allowed memory range`
- `R1 type=rdonly_untrusted_mem expected=`
- GPL license section present: yes.
