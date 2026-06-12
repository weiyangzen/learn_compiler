# Research: sources/linux/tools/testing/selftests/bpf/progs/kfunc_call_test.c
## Purpose
This file is a focused Linux BPF selftest source for positive kfunc call coverage including sockets, references, syscall programs, and test-module kfuncs. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`, `"../test_kmods/bpf_testmod_kfunc.h"`.
- Local/declared structs: `bpf_sock`, `prog_test_ref_kfunc`, `prog_test_pass1`, `prog_test_pass2`, `syscall_test_args`, `ctx_val`, `bpf_testmod_ctx`.
- BPF maps:
- `ctx_map (BPF_MAP_TYPE_ARRAY)`
- Globals/data symbols: `kfunc_call_test5`, `kfunc_call_test4`, `kfunc_call_test2`, `kfunc_call_test1`, `kfunc_call_test_ref_btf_id`, `kfunc_call_test_pass`, `kfunc_syscall_test`, `kfunc_syscall_test_null`, `kfunc_call_test_get_mem`, `kfunc_call_test_static_unused_arg`, `kfunc_call_ctx`, `_license`.
- BPF helper/kfunc calls observed: `bpf_sk_fullsock`, `bpf_kfunc_call_test5`, `bpf_get_prandom_u32`, `bpf_kfunc_call_test4`, `bpf_kfunc_call_test2`, `bpf_kfunc_call_test1`, `bpf_kfunc_call_test_acquire`, `bpf_kfunc_call_test_release`, `bpf_kfunc_call_test_pass_ctx`, `bpf_kfunc_call_test_pass1`, `bpf_kfunc_call_test_pass2`, `bpf_kfunc_call_test_mem_len_pass1`, `bpf_kfunc_call_test_mem_len_fail2`, `bpf_kfunc_call_test_get_rdwr_mem`, `bpf_kfunc_call_test_get_rdonly_mem`, `bpf_kfunc_call_test_static_unused_arg`, `bpf_testmod_ctx_create`, `bpf_map_lookup_elem`, `bpf_kptr_xchg`, `bpf_testmod_ctx_release`.

## Control Flow
- Program entry is organized by SEC annotations: `tc`, `syscall`, `.maps`, `license`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `kfunc_call_test5 [SEC("tc")]`
- `kfunc_call_test5_asm [SEC("tc")]`
- `kfunc_call_test4 [SEC("tc")]`
- `kfunc_call_test2 [SEC("tc")]`
- `kfunc_call_test1 [SEC("tc")]`
- `kfunc_call_test_ref_btf_id [SEC("tc")]`
- `kfunc_call_test_pass [SEC("tc")]`
- `kfunc_syscall_test [SEC("syscall")]`
- `kfunc_syscall_test_null [SEC("syscall")]`
- `kfunc_call_test_get_mem [SEC("tc")]`
- `kfunc_call_test_static_unused_arg [SEC("tc")]`
- `kfunc_call_ctx [SEC("tc")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF selftest kernel module kfunc declarations, selftest verifier annotation macros.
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
- Source length: 315 lines.
- SEC sections: `tc`, `syscall`, `.maps`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- Verifier/test attributes present: `__naked`.
- GPL license section present: yes.
