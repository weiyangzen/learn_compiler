# Research: sources/linux/tools/testing/selftests/bpf/progs/freplace_connect_v4_prog.c

## Purpose
BPF sock_addr/socket selftest that rewrites, validates, or observes socket addressing behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program new_connect_v4_prog (freplace/connect_v4_prog)`

## Control Flow
- `new_connect_v4_prog` attaches at `freplace/connect_v4_prog` and implements the section-specific assertion with direct C logic.

## Dependencies
- Source-level dependencies are `<linux/stddef.h>`, `<linux/ipv6.h>`, `<linux/bpf.h>`, `<linux/in.h>`, `<sys/socket.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `freplace/connect_v4_prog`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/stddef.h>`, `<linux/ipv6.h>`, `<linux/bpf.h>`, `<linux/in.h>`, `<sys/socket.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
