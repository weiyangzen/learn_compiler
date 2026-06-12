# Research: sources/linux/tools/testing/selftests/bpf/progs/get_branch_snapshot.c

## Purpose
Perf branch snapshot helper selftest for tracing contexts. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program test1 (license)`
- `program test1 (fexit/bpf_testmod_loop_test)`
- `global __u64 test1_hits = 0`
- `global __u64 address_low = 0`
- `global __u64 address_high = 0`
- `global int wasted_entries = 0`
- `global long total_entries = 0`
- `helper bpf_get_branch_snapshot`
Type declarations visible in this file include `struct perf_branch_entry`.

## Control Flow
- `test1` attaches at `license` and implements the section-specific assertion with direct C logic.
- `test1` attaches at `fexit/bpf_testmod_loop_test` and calls `bpf_get_branch_snapshot`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- BPF helper/kfunc calls used in the source include `bpf_get_branch_snapshot`.
- Local preprocessor symbols shape test cases: `ENTRY_CNT`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `fexit/bpf_testmod_loop_test`.
- Top-level globals such as `__u64 test1_hits`, `__u64 address_low`, `__u64 address_high`, `int wasted_entries`, `long total_entries` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Important local macros/constants: `ENTRY_CNT`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
