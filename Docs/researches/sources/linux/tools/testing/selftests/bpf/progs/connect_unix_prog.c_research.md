# Research: sources/linux/tools/testing/selftests/bpf/progs/connect_unix_prog.c

## Purpose
BPF sock_addr/socket selftest that rewrites, validates, or observes socket addressing behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program connect_unix_prog (cgroup/connect_unix)`
- `program connect_unix_deny_prog (cgroup/connect_unix)`
- `helper bpf_cast_to_kern_ctx`
- `helper bpf_core_cast`
- `helper bpf_sock_addr_set_sun_path`

## Control Flow
- `connect_unix_prog` attaches at `cgroup/connect_unix` and calls `bpf_cast_to_kern_ctx`, `bpf_core_cast`, `bpf_sock_addr_set_sun_path`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `connect_unix_deny_prog` attaches at `cgroup/connect_unix` and has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<string.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`, `"bpf_kfuncs.h"`.
- BPF helper/kfunc calls used in the source include `bpf_cast_to_kern_ctx`, `bpf_core_cast`, `bpf_sock_addr_set_sun_path`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `cgroup/connect_unix`, `cgroup/connect_unix`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<string.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_core_read.h>`, `"bpf_kfuncs.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
