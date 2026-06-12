# Research: sources/linux/tools/testing/selftests/bpf/progs/freplace_progmap.c

## Purpose
BPF-to-BPF function replacement selftest that validates attach targets, replacement signatures, and verifier/link behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map cpu_map (BPF_MAP_TYPE_CPUMAP)`
- `program SEC (.maps)`
- `program xdp_drop_prog (xdp/cpumap)`
- `program xdp_cpumap_prog (freplace)`
- `helper bpf_redirect_map`

## Control Flow
- `SEC` attaches at `.maps` and implements the section-specific assertion with direct C logic.
- `xdp_drop_prog` attaches at `xdp/cpumap` and implements the section-specific assertion with direct C logic.
- `xdp_cpumap_prog` attaches at `freplace` and calls `bpf_redirect_map`.

## Dependencies
- Source-level dependencies are `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`.
- BPF helper/kfunc calls used in the source include `bpf_redirect_map`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `.maps`, `xdp/cpumap`, `freplace`.
- Maps provide the user-space synchronization surface: `cpu_map (BPF_MAP_TYPE_CPUMAP)`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
