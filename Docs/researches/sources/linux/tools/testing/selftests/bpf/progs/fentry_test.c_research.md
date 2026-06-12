# Research: sources/linux/tools/testing/selftests/bpf/progs/fentry_test.c

## Purpose
Tracing selftest for fentry/fexit/session attachment and helper visibility over function arguments, return values, or instruction pointers. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program test1 (license)`
- `program test1 (fentry/bpf_fentry_test1)`
- `program test2 (fentry/bpf_fentry_test2)`
- `program test3 (fentry/bpf_fentry_test3)`
- `program test4 (fentry/bpf_fentry_test4)`
- `program test5 (fentry/bpf_fentry_test5)`
- `program test6 (fentry/bpf_fentry_test6)`
- `program test7 (fentry/bpf_fentry_test7)`
- `program test8 (fentry/bpf_fentry_test8)`
- `global __u64 test1_result = 0`
- `global __u64 test7_result = 0`
Type declarations visible in this file include `struct bpf_fentry_test_t`.

## Control Flow
- `test1` attaches at `license` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test1` attaches at `fentry/bpf_fentry_test1` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test2` attaches at `fentry/bpf_fentry_test2` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test3` attaches at `fentry/bpf_fentry_test3` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test4` attaches at `fentry/bpf_fentry_test4` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test5` attaches at `fentry/bpf_fentry_test5` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test6` attaches at `fentry/bpf_fentry_test6` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test7` attaches at `fentry/bpf_fentry_test7` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test8` attaches at `fentry/bpf_fentry_test8` and has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `fentry/bpf_fentry_test1`, `fentry/bpf_fentry_test2`, `fentry/bpf_fentry_test3`, `fentry/bpf_fentry_test4`, `fentry/bpf_fentry_test5`, `fentry/bpf_fentry_test6`, `fentry/bpf_fentry_test7`, `fentry/bpf_fentry_test8`.
- Top-level globals such as `__u64 test1_result`, `__u64 test7_result` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
