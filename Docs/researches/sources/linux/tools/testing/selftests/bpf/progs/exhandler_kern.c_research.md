# Research: sources/linux/tools/testing/selftests/bpf/progs/exhandler_kern.c

## Purpose
BPF exception selftest covering throw/assert/control-flow behavior and verifier-visible failure cases. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program trace_task_newtask (license)`
- `program trace_task_newtask (tp_btf/task_newtask)`
- `global unsigned int exception_triggered`
- `global int test_pid`
- `helper bpf_get_current_pid_tgid`

## Control Flow
- `trace_task_newtask` attaches at `license` and filters or records the current test process; calls `bpf_get_current_pid_tgid`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `trace_task_newtask` attaches at `tp_btf/task_newtask` and filters or records the current test process; calls `bpf_get_current_pid_tgid`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_core_read.h>`.
- BPF helper/kfunc calls used in the source include `bpf_get_current_pid_tgid`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `tp_btf/task_newtask`.
- Top-level globals such as `unsigned int exception_triggered`, `int test_pid` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_core_read.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
