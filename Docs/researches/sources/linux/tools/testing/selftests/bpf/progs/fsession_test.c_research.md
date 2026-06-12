# Research: sources/linux/tools/testing/selftests/bpf/progs/fsession_test.c

## Purpose
Tracing selftest for fentry/fexit/session attachment and helper visibility over function arguments, return values, or instruction pointers. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program test1 (license)`
- `program test1 (fsession/bpf_fentry_test1)`
- `program test2 (fsession/bpf_fentry_test3)`
- `program test3 (fsession/bpf_fentry_test4)`
- `program test4 (fsession/bpf_fentry_test5)`
- `program test5 (fsession/bpf_fentry_test7)`
- `program test6 (fsession/bpf_fentry_test1)`
- `program test7 (fsession/bpf_fentry_test1)`
- `program test8 (fsession/bpf_fentry_test1)`
- `program test9 (fsession/bpf_fentry_test1)`
- `program test10 (fexit/bpf_fentry_test1)`
- `program test11 (fentry/bpf_fentry_test1)`
- `global __u64 test1_entry_result = 0`
- `global __u64 test1_exit_result = 0`
- `global __u64 test2_exit_result = 0`
- `global __u64 test3_exit_result = 0`
- `global __u64 test4_exit_result = 0`
- `global __u64 test5_exit_result = 0`
- `global __u64 test6_exit_result = 0`
- `global __u64 test7_exit_ok = 0`
- `global __u64 test8_exit_ok = 0`
- `global __u64 test9_exit_result = 0`
- `helper bpf_get_func_ip`
- `helper bpf_session_cookie`
- `helper bpf_session_is_return`

## Control Flow
- `test1` attaches at `license` and calls `bpf_session_is_return`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test1` attaches at `fsession/bpf_fentry_test1` and calls `bpf_session_is_return`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test2` attaches at `fsession/bpf_fentry_test3` and calls `bpf_session_is_return`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test3` attaches at `fsession/bpf_fentry_test4` and calls `bpf_session_is_return`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test4` attaches at `fsession/bpf_fentry_test5` and calls `bpf_session_is_return`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test5` attaches at `fsession/bpf_fentry_test7` and calls `bpf_session_is_return`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test6` attaches at `fsession/bpf_fentry_test1` and calls `bpf_get_func_ip`, `bpf_session_is_return`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test7` attaches at `fsession/bpf_fentry_test1` and calls `bpf_session_cookie`, `bpf_session_is_return`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test8` attaches at `fsession/bpf_fentry_test1` and calls `bpf_session_cookie`, `bpf_session_is_return`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test9` attaches at `fsession/bpf_fentry_test1` and calls `bpf_session_cookie`, `bpf_session_is_return`; has zero-return paths used for filtering, denial, or success depending on attach type.
- The remaining 2 section programs follow the same selftest pattern and broaden coverage across related attach points or failure modes.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- BPF helper/kfunc calls used in the source include `bpf_get_func_ip`, `bpf_session_cookie`, `bpf_session_is_return`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `fsession/bpf_fentry_test1`, `fsession/bpf_fentry_test3`, `fsession/bpf_fentry_test4`, `fsession/bpf_fentry_test5`, `fsession/bpf_fentry_test7`, `fsession/bpf_fentry_test1`, `fsession/bpf_fentry_test1`, `fsession/bpf_fentry_test1`, `fsession/bpf_fentry_test1`, and 2 more.
- Top-level globals such as `__u64 test1_entry_result`, `__u64 test1_exit_result`, `__u64 test2_exit_result`, `__u64 test3_exit_result`, `__u64 test4_exit_result`, `__u64 test5_exit_result`, `__u64 test6_exit_result`, `__u64 test7_exit_ok`, and 2 more are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
