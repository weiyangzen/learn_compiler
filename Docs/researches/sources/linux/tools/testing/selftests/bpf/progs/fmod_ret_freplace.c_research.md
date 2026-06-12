# Research: sources/linux/tools/testing/selftests/bpf/progs/fmod_ret_freplace.c

## Purpose
BPF-to-BPF function replacement selftest that validates attach targets, replacement signatures, and verifier/link behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program fmod_ret_test (fmod_ret/security_new_get_constant)`

## Control Flow
- `fmod_ret_test` attaches at `fmod_ret/security_new_get_constant` and implements the section-specific assertion with direct C logic.

## Dependencies
- Source-level dependencies are `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `fmod_ret/security_new_get_constant`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
