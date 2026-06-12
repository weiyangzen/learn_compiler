# Research: sources/linux/tools/testing/selftests/bpf/progs/connect4_prog.c

## Purpose
BPF sock_addr/socket selftest that rewrites, validates, or observes socket addressing behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program connect_v4_prog (cgroup/connect4)`
- `program connect_v4_deny_prog (cgroup/connect4)`
- `global const char cubic[] = "cubic"`
- `helper bpf_bind`
- `helper bpf_getsockopt`
- `helper bpf_htonl`
- `helper bpf_htons`
- `helper bpf_setsockopt`
- `helper bpf_sk_lookup_tcp`
- `helper bpf_sk_lookup_udp`
- `helper bpf_sk_release`
- `helper bpf_strncmp`

## Control Flow
- `connect_v4_prog` attaches at `cgroup/connect4` and reads or mutates context fields; calls `bpf_htonl`, `bpf_htons`, `bpf_sk_lookup_tcp`, `bpf_sk_lookup_udp`, `bpf_sk_release`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `connect_v4_deny_prog` attaches at `cgroup/connect4` and has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<string.h>`, `<linux/stddef.h>`, `<linux/bpf.h>`, `<linux/in.h>`, `<linux/in6.h>`, `<linux/tcp.h>`, `<linux/if.h>`, `<errno.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`.
- BPF helper/kfunc calls used in the source include `bpf_bind`, `bpf_getsockopt`, `bpf_htonl`, `bpf_htons`, `bpf_setsockopt`, `bpf_sk_lookup_tcp`, `bpf_sk_lookup_udp`, `bpf_sk_release`, `bpf_strncmp`.
- Local preprocessor symbols shape test cases: `SRC_REWRITE_IP4`, `DST_REWRITE_IP4`, `DST_REWRITE_PORT4`, `TCP_CA_NAME_MAX`, `TCP_NOTSENT_LOWAT`, `IFNAMSIZ`, `SOL_TCP`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `cgroup/connect4`, `cgroup/connect4`.
- Top-level globals such as `const char cubic[]` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Socket lookup results require `bpf_sk_release`; address fields must stay in network byte order where helpers expect it.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<string.h>`, `<linux/stddef.h>`, `<linux/bpf.h>`, `<linux/in.h>`, `<linux/in6.h>`, `<linux/tcp.h>`, `<linux/if.h>`, `<errno.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`.
- Important local macros/constants: `SRC_REWRITE_IP4`, `DST_REWRITE_IP4`, `DST_REWRITE_PORT4`, `TCP_CA_NAME_MAX`, `TCP_NOTSENT_LOWAT`, `IFNAMSIZ`, `SOL_TCP`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
