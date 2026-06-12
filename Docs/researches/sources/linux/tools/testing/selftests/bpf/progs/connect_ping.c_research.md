# Research: sources/linux/tools/testing/selftests/bpf/progs/connect_ping.c

## Purpose
BPF sock_addr/socket selftest that rewrites, validates, or observes socket addressing behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program connect_v4_prog (cgroup/connect4)`
- `program connect_v6_prog (cgroup/connect6)`
- `global __u32 has_error = 0`
- `global __u32 invocations_v4 = 0`
- `global __u32 invocations_v6 = 0`
- `helper bpf_bind`
- `helper bpf_htonl`

## Control Flow
- `connect_v4_prog` attaches at `cgroup/connect4` and calls `bpf_bind`, `bpf_htonl`.
- `connect_v6_prog` attaches at `cgroup/connect6` and calls `bpf_bind`.

## Dependencies
- Source-level dependencies are `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `<netinet/in.h>`, `<sys/socket.h>`.
- BPF helper/kfunc calls used in the source include `bpf_bind`, `bpf_htonl`.
- Local preprocessor symbols shape test cases: `BINDADDR_V6`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `cgroup/connect4`, `cgroup/connect6`.
- Top-level globals such as `__u32 has_error`, `__u32 invocations_v4`, `__u32 invocations_v6` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `<netinet/in.h>`, `<sys/socket.h>`.
- Important local macros/constants: `BINDADDR_V6`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
