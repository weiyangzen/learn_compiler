# Research: sources/linux/tools/testing/selftests/bpf/progs/connect6_prog.c

## Purpose
BPF sock_addr/socket selftest that rewrites, validates, or observes socket addressing behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program connect_v6_prog (cgroup/connect6)`
- `program connect_v6_deny_prog (cgroup/connect6)`
- `helper bpf_bind`
- `helper bpf_htonl`
- `helper bpf_htons`
- `helper bpf_sk_lookup_tcp`
- `helper bpf_sk_lookup_udp`
- `helper bpf_sk_release`

## Control Flow
- `connect_v6_prog` attaches at `cgroup/connect6` and reads or mutates context fields; calls `bpf_bind`, `bpf_htonl`, `bpf_htons`, `bpf_sk_lookup_tcp`, `bpf_sk_lookup_udp`, and 1 more; has zero-return paths used for filtering, denial, or success depending on attach type.
- `connect_v6_deny_prog` attaches at `cgroup/connect6` and has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<string.h>`, `<linux/stddef.h>`, `<linux/bpf.h>`, `<linux/in.h>`, `<linux/in6.h>`, `<sys/socket.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`.
- BPF helper/kfunc calls used in the source include `bpf_bind`, `bpf_htonl`, `bpf_htons`, `bpf_sk_lookup_tcp`, `bpf_sk_lookup_udp`, `bpf_sk_release`.
- Local preprocessor symbols shape test cases: `SRC_REWRITE_IP6_0`, `SRC_REWRITE_IP6_1`, `SRC_REWRITE_IP6_2`, `SRC_REWRITE_IP6_3`, `DST_REWRITE_IP6_0`, `DST_REWRITE_IP6_1`, `DST_REWRITE_IP6_2`, `DST_REWRITE_IP6_3`, `DST_REWRITE_PORT6`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `cgroup/connect6`, `cgroup/connect6`.

## Risks
- Socket lookup results require `bpf_sk_release`; address fields must stay in network byte order where helpers expect it.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<string.h>`, `<linux/stddef.h>`, `<linux/bpf.h>`, `<linux/in.h>`, `<linux/in6.h>`, `<sys/socket.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`.
- Important local macros/constants: `SRC_REWRITE_IP6_0`, `SRC_REWRITE_IP6_1`, `SRC_REWRITE_IP6_2`, `SRC_REWRITE_IP6_3`, `DST_REWRITE_IP6_0`, `DST_REWRITE_IP6_1`, `DST_REWRITE_IP6_2`, `DST_REWRITE_IP6_3`, `DST_REWRITE_PORT6`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
