# Research: sources/linux/tools/testing/selftests/bpf/progs/connect_force_port4.c

## Purpose
BPF sock_addr/socket selftest that rewrites, validates, or observes socket addressing behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map service_mapping (BPF_MAP_TYPE_SK_STORAGE)`
- `program SEC (license)`
- `program SEC (.maps)`
- `program connect4 (cgroup/connect4)`
- `program getsockname4 (cgroup/getsockname4)`
- `program getpeername4 (cgroup/getpeername4)`
- `global __u16 port = 0`
- `helper bpf_bind`
- `helper bpf_htonl`
- `helper bpf_htons`
- `helper bpf_sk_storage_get`
Type declarations visible in this file include `struct svc_addr`.

## Control Flow
- `SEC` attaches at `license` and implements the section-specific assertion with direct C logic.
- `SEC` attaches at `.maps` and reads or mutates context fields; calls `bpf_bind`, `bpf_htonl`, `bpf_htons`, `bpf_sk_storage_get`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `connect4` attaches at `cgroup/connect4` and reads or mutates context fields; calls `bpf_bind`, `bpf_htonl`, `bpf_htons`, `bpf_sk_storage_get`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `getsockname4` attaches at `cgroup/getsockname4` and reads or mutates context fields; calls `bpf_htonl`, `bpf_htons`.
- `getpeername4` attaches at `cgroup/getpeername4` and reads or mutates context fields; calls `bpf_htons`, `bpf_sk_storage_get`.

## Dependencies
- Source-level dependencies are `<string.h>`, `<stdbool.h>`, `<linux/bpf.h>`, `<linux/in.h>`, `<linux/in6.h>`, `<sys/socket.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `<bpf_sockopt_helpers.h>`.
- BPF helper/kfunc calls used in the source include `bpf_bind`, `bpf_htonl`, `bpf_htons`, `bpf_sk_storage_get`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `.maps`, `cgroup/connect4`, `cgroup/getsockname4`, `cgroup/getpeername4`.
- Maps provide the user-space synchronization surface: `service_mapping (BPF_MAP_TYPE_SK_STORAGE)`.
- Top-level globals such as `__u16 port` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<string.h>`, `<stdbool.h>`, `<linux/bpf.h>`, `<linux/in.h>`, `<linux/in6.h>`, `<sys/socket.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `<bpf_sockopt_helpers.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
