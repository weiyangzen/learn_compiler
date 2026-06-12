# Research: sources/linux/tools/testing/selftests/bpf/progs/kfunc_call_fail.c
## Purpose
This file is a focused Linux BPF selftest source for negative kfunc verifier coverage for invalid call contexts, references, and arguments. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `"../test_kmods/bpf_testmod_kfunc.h"`.
- Local/declared structs: `syscall_test_args`, `prog_test_ref_kfunc`.
- Globals/data symbols: `kfunc_syscall_test_fail`, `kfunc_syscall_test_null_fail`, `kfunc_call_test_get_mem_fail_rdonly`, `kfunc_call_test_get_mem_fail_use_after_free`, `kfunc_call_test_get_mem_fail_oob`, `not_const_size`, `kfunc_call_test_get_mem_fail_not_const`, `kfunc_call_test_mem_acquire_fail`, `kfunc_call_test_pointer_arg_type_mismatch`, `_license`.
- BPF helper/kfunc calls observed: `bpf_kfunc_call_test_mem_len_pass1`, `bpf_kfunc_call_test_acquire`, `bpf_kfunc_call_test_get_rdonly_mem`, `bpf_kfunc_call_test_release`, `bpf_kfunc_call_test_get_rdwr_mem`, `bpf_kfunc_call_test_acq_rdonly_mem`, `bpf_kfunc_call_int_mem_release`, `bpf_kfunc_call_test_pass_ctx`.

## Control Flow
- Program entry is organized by SEC annotations: `?syscall`, `?tc`, `license`.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `kfunc_syscall_test_fail [SEC("?syscall")]`
- `kfunc_syscall_test_null_fail [SEC("?syscall")]`
- `kfunc_call_test_get_mem_fail_rdonly [SEC("?tc")]`
- `kfunc_call_test_get_mem_fail_use_after_free [SEC("?tc")]`
- `kfunc_call_test_get_mem_fail_oob [SEC("?tc")]`
- `kfunc_call_test_get_mem_fail_not_const [SEC("?tc")]`
- `kfunc_call_test_mem_acquire_fail [SEC("?tc")]`
- `kfunc_call_test_pointer_arg_type_mismatch [SEC("?tc")]`

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, BPF selftest kernel module kfunc declarations.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Depends on the selftest test module being present for test-only kfuncs or probe targets.

## Risks
- Main risk is silent drift between this object and the userspace selftest expectations that load it.

## Test/Build Signals
- Source length: 160 lines.
- SEC sections: `?syscall`, `?tc`, `license`.
- Annotation profile: runtime-oriented BPF object without explicit bpf_misc success/failure annotations in this file.
- GPL license section present: yes.
