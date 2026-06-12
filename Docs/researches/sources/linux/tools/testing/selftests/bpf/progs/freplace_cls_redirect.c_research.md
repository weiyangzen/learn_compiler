# Research: sources/linux/tools/testing/selftests/bpf/progs/freplace_cls_redirect.c

## Purpose
BPF-to-BPF function replacement selftest that validates attach targets, replacement signatures, and verifier/link behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map sock_map (BPF_MAP_TYPE_SOCKMAP)`
- `program SEC (.maps)`
- `program freplace_cls_redirect_test (freplace/cls_redirect)`
- `helper bpf_map_lookup_elem`
- `helper bpf_map_update_elem`
- `helper bpf_sk_release`

## Control Flow
- `SEC` attaches at `.maps` and calls `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_sk_release`.
- `freplace_cls_redirect_test` attaches at `freplace/cls_redirect` and calls `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_sk_release`.

## Dependencies
- Source-level dependencies are `<linux/stddef.h>`, `<linux/bpf.h>`, `<linux/pkt_cls.h>`, `<bpf/bpf_endian.h>`, `<bpf/bpf_helpers.h>`.
- BPF helper/kfunc calls used in the source include `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_sk_release`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `.maps`, `freplace/cls_redirect`.
- Maps provide the user-space synchronization surface: `sock_map (BPF_MAP_TYPE_SOCKMAP)`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/stddef.h>`, `<linux/bpf.h>`, `<linux/pkt_cls.h>`, `<bpf/bpf_endian.h>`, `<bpf/bpf_helpers.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
