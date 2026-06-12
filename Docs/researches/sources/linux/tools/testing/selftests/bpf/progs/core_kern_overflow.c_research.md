# Research: sources/linux/tools/testing/selftests/bpf/progs/core_kern_overflow.c

## Purpose
CO-RE selftest program that validates BTF field relocation against kernel or fixture types. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program core_relo_proto (raw_tracepoint/sys_enter)`
- `global int proto_out`
- `helper bpf_core_type_exists`

## Control Flow
- `core_relo_proto` attaches at `raw_tracepoint/sys_enter` and calls `bpf_core_type_exists`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_core_read.h>`.
- BPF helper/kfunc calls used in the source include `bpf_core_type_exists`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `raw_tracepoint/sys_enter`.
- Top-level globals such as `int proto_out` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- This file is intentionally negative or edge-case oriented; a successful selftest may require verifier rejection for selected programs.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_core_read.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
