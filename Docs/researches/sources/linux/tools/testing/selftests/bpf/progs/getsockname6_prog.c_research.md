# Research: sources/linux/tools/testing/selftests/bpf/progs/getsockname6_prog.c

## Purpose
BPF sock_addr/socket selftest that rewrites, validates, or observes socket addressing behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program getsockname_v6_prog (cgroup/getsockname6)`
- `helper bpf_htonl`
- `helper bpf_htons`

## Control Flow
- `getsockname_v6_prog` attaches at `cgroup/getsockname6` and reads or mutates context fields; calls `bpf_htonl`, `bpf_htons`.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<string.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `<bpf/bpf_core_read.h>`, `"bpf_kfuncs.h"`.
- BPF helper/kfunc calls used in the source include `bpf_htonl`, `bpf_htons`.
- Local preprocessor symbols shape test cases: `REWRITE_ADDRESS_IP6_0`, `REWRITE_ADDRESS_IP6_1`, `REWRITE_ADDRESS_IP6_2`, `REWRITE_ADDRESS_IP6_3`, `REWRITE_ADDRESS_PORT6`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `cgroup/getsockname6`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<string.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `<bpf/bpf_core_read.h>`, `"bpf_kfuncs.h"`.
- Important local macros/constants: `REWRITE_ADDRESS_IP6_0`, `REWRITE_ADDRESS_IP6_1`, `REWRITE_ADDRESS_IP6_2`, `REWRITE_ADDRESS_IP6_3`, `REWRITE_ADDRESS_PORT6`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
