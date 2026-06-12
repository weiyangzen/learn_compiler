# Research: sources/linux/tools/testing/selftests/bpf/progs/dummy_st_ops_fail.c

## Purpose
Struct-ops selftest that checks accepted or rejected dummy_ops program definitions. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program test_unsupported_field_sleepable (license)`
- `program test_unsupported_field_sleepable (struct_ops.s/test_2)`
Type declarations visible in this file include `struct bpf_dummy_ops`.

## Control Flow
- `test_unsupported_field_sleepable` attaches at `license` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_unsupported_field_sleepable` attaches at `struct_ops.s/test_2` and has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `struct_ops.s/test_2`.
- The filename marks expected verifier/load outcome and is part of the selftest contract.

## Risks
- This file is intentionally negative or edge-case oriented; a successful selftest may require verifier rejection for selected programs.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Contains inline verifier annotations or assertions whose messages/outcomes are consumed by the runtime selftests.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
