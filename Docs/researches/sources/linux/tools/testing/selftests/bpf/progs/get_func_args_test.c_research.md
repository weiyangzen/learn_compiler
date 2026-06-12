# Research: sources/linux/tools/testing/selftests/bpf/progs/get_func_args_test.c

## Purpose
Tracing selftest for fentry/fexit/session attachment and helper visibility over function arguments, return values, or instruction pointers. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program test1 (license)`
- `program test1 (fentry/bpf_fentry_test1)`
- `program test2 (fexit/bpf_fentry_test2)`
- `program fmod_ret_test (fmod_ret/bpf_modify_return_test)`
- `program fexit_test (fexit/bpf_modify_return_test)`
- `program tp_test1 (tp_btf/bpf_testmod_fentry_test1_tp)`
- `program tp_test2 (tp_btf/bpf_testmod_fentry_test2_tp)`
- `global __u64 test1_result = 0`
- `helper bpf_get_func_arg`
- `helper bpf_get_func_arg_cnt`
- `helper bpf_get_func_ret`

## Control Flow
- `test1` attaches at `license` and records status in global `err`; calls `bpf_get_func_arg`, `bpf_get_func_arg_cnt`, `bpf_get_func_ret`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test1` attaches at `fentry/bpf_fentry_test1` and records status in global `err`; calls `bpf_get_func_arg`, `bpf_get_func_arg_cnt`, `bpf_get_func_ret`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test2` attaches at `fexit/bpf_fentry_test2` and records status in global `err`; calls `bpf_get_func_arg`, `bpf_get_func_arg_cnt`, `bpf_get_func_ret`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `fmod_ret_test` attaches at `fmod_ret/bpf_modify_return_test` and records status in global `err`; calls `bpf_get_func_arg`, `bpf_get_func_arg_cnt`, `bpf_get_func_ret`.
- `fexit_test` attaches at `fexit/bpf_modify_return_test` and records status in global `err`; calls `bpf_get_func_arg`, `bpf_get_func_arg_cnt`, `bpf_get_func_ret`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `tp_test1` attaches at `tp_btf/bpf_testmod_fentry_test1_tp` and records status in global `err`; calls `bpf_get_func_arg`, `bpf_get_func_arg_cnt`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `tp_test2` attaches at `tp_btf/bpf_testmod_fentry_test2_tp` and records status in global `err`; calls `bpf_get_func_arg`, `bpf_get_func_arg_cnt`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<errno.h>`.
- BPF helper/kfunc calls used in the source include `bpf_get_func_arg`, `bpf_get_func_arg_cnt`, `bpf_get_func_ret`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `fentry/bpf_fentry_test1`, `fexit/bpf_fentry_test2`, `fmod_ret/bpf_modify_return_test`, `fexit/bpf_modify_return_test`, `tp_btf/bpf_testmod_fentry_test1_tp`, `tp_btf/bpf_testmod_fentry_test2_tp`.
- Top-level globals such as `__u64 test1_result` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<errno.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
