# Research: sources/linux/tools/testing/selftests/bpf/progs/empty_skb.c

## Purpose
Packet-processing selftest for skb/XDP helper behavior and checksum or decapsulation edge cases. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program SEC (license)`
- `program redirect_ingress (lwt_xmit)`
- `program redirect_egress (lwt_xmit)`
- `program tc_redirect_ingress (tc)`
- `program tc_redirect_egress (tc)`
- `program tc_adjust_room (tc)`
- `global int ifindex`
- `global int ret`
- `helper bpf_clone_redirect`
- `helper bpf_skb_adjust_room`

## Control Flow
- `SEC` attaches at `license` and calls `bpf_clone_redirect`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `redirect_ingress` attaches at `lwt_xmit` and calls `bpf_clone_redirect`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `redirect_egress` attaches at `lwt_xmit` and calls `bpf_clone_redirect`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `tc_redirect_ingress` attaches at `tc` and calls `bpf_clone_redirect`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `tc_redirect_egress` attaches at `tc` and calls `bpf_clone_redirect`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `tc_adjust_room` attaches at `tc` and calls `bpf_skb_adjust_room`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`.
- BPF helper/kfunc calls used in the source include `bpf_clone_redirect`, `bpf_skb_adjust_room`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `lwt_xmit`, `lwt_xmit`, `tc`, `tc`, `tc`.
- Top-level globals such as `int ifindex`, `int ret` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
