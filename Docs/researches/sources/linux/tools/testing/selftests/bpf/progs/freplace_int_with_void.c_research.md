# Research: sources/linux/tools/testing/selftests/bpf/progs/freplace_int_with_void.c

## Purpose
BPF-to-BPF function replacement selftest that validates attach targets, replacement signatures, and verifier/link behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program test_freplace_int_with_void (freplace/global_func2)`

## Control Flow
- `test_freplace_int_with_void` attaches at `freplace/global_func2` and implements the section-specific assertion with direct C logic.

## Dependencies
- Source-level dependencies are `<linux/bpf.h>`, `<linux/pkt_cls.h>`, `<bpf/bpf_helpers.h>`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `freplace/global_func2`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/bpf.h>`, `<linux/pkt_cls.h>`, `<bpf/bpf_helpers.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
