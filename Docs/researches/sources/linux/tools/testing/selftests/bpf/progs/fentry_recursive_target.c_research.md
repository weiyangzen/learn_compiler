# Research: sources/linux/tools/testing/selftests/bpf/progs/fentry_recursive_target.c

## Purpose
Tracing selftest for fentry/fexit/session attachment and helper visibility over function arguments, return values, or instruction pointers. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program test1 (license)`
- `program test1 (fentry/bpf_testmod_fentry_test1)`
- `program fentry_target (raw_tp/sys_enter)`

## Control Flow
- `test1` attaches at `license` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test1` attaches at `fentry/bpf_testmod_fentry_test1` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `fentry_target` attaches at `raw_tp/sys_enter` and has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `fentry/bpf_testmod_fentry_test1`, `raw_tp/sys_enter`.

## Risks
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
