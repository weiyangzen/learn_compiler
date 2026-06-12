# Research: sources/linux/tools/testing/selftests/bpf/progs/connect4_dropper.c

## Purpose
BPF sock_addr/socket selftest that rewrites, validates, or observes socket addressing behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program connect_v4_dropper (cgroup/connect4)`
- `helper bpf_htons`

## Control Flow
- `connect_v4_dropper` attaches at `cgroup/connect4` and reads or mutates context fields; calls `bpf_htons`.

## Dependencies
- Source-level dependencies are `<string.h>`, `<linux/stddef.h>`, `<linux/bpf.h>`, `<sys/socket.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`.
- BPF helper/kfunc calls used in the source include `bpf_htons`.
- Local preprocessor symbols shape test cases: `VERDICT_REJECT`, `VERDICT_PROCEED`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `cgroup/connect4`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<string.h>`, `<linux/stddef.h>`, `<linux/bpf.h>`, `<sys/socket.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`.
- Important local macros/constants: `VERDICT_REJECT`, `VERDICT_PROCEED`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
