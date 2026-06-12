# Research: sources/linux/tools/testing/selftests/bpf/progs/dummy_st_ops_success.c

## Purpose
Struct-ops selftest that checks accepted or rejected dummy_ops program definitions. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program test_1 (license)`
- `program test_1 (struct_ops/test_1)`
- `program test_2 (struct_ops/test_2)`
- `program test_sleepable (struct_ops.s/test_sleepable)`
Type declarations visible in this file include `struct bpf_dummy_ops`.

## Control Flow
- `test_1` attaches at `license` and implements the section-specific assertion with direct C logic.
- `test_1` attaches at `struct_ops/test_1` and implements the section-specific assertion with direct C logic.
- `test_2` attaches at `struct_ops/test_2` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_sleepable` attaches at `struct_ops.s/test_sleepable` and has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `struct_ops/test_1`, `struct_ops/test_2`, `struct_ops.s/test_sleepable`.
- The filename marks expected verifier/load outcome and is part of the selftest contract.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
