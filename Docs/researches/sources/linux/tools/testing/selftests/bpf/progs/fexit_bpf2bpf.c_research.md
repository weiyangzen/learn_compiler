# Research: sources/linux/tools/testing/selftests/bpf/progs/fexit_bpf2bpf.c

## Purpose
Tracing selftest for fentry/fexit/session attachment and helper visibility over function arguments, return values, or instruction pointers. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program test_main (fexit/test_pkt_access)`
- `program test_subprog1 (fexit/test_pkt_access_subprog1)`
- `program test_subprog3 (fexit/test_pkt_access_subprog2)`
- `program test_subprog3 (fexit/test_pkt_access_subprog3)`
- `program new_get_skb_len (freplace/get_skb_len)`
- `program new_get_skb_ifindex (freplace/get_skb_ifindex)`
- `program new_get_constant (freplace/get_constant)`
- `program new_test_pkt_write_access_subprog (freplace/test_pkt_write_access_subprog)`
- `global __u64 test_result = 0`
- `global __u64 test_result_subprog2 = 0`
- `helper bpf_probe_read_kernel`
- `helper bpf_skb_load_bytes`
Type declarations visible in this file include `struct sk_buff`, `struct args_subprog2`.

## Control Flow
- `test_main` attaches at `fexit/test_pkt_access` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_subprog1` attaches at `fexit/test_pkt_access_subprog1` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_subprog3` attaches at `fexit/test_pkt_access_subprog2` and reads or mutates context fields; calls `bpf_probe_read_kernel`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_subprog3` attaches at `fexit/test_pkt_access_subprog3` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `new_get_skb_len` attaches at `freplace/get_skb_len` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `new_get_skb_ifindex` attaches at `freplace/get_skb_ifindex` and calls `bpf_skb_load_bytes`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `new_get_constant` attaches at `freplace/get_constant` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `new_test_pkt_write_access_subprog` attaches at `freplace/test_pkt_write_access_subprog` and has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<linux/stddef.h>`, `<linux/if_ether.h>`, `<linux/ipv6.h>`, `<linux/bpf.h>`, `<linux/tcp.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `<bpf/bpf_tracing.h>`.
- BPF helper/kfunc calls used in the source include `bpf_probe_read_kernel`, `bpf_skb_load_bytes`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `fexit/test_pkt_access`, `fexit/test_pkt_access_subprog1`, `fexit/test_pkt_access_subprog2`, `fexit/test_pkt_access_subprog3`, `freplace/get_skb_len`, `freplace/get_skb_ifindex`, `freplace/get_constant`, `freplace/test_pkt_write_access_subprog`.
- Top-level globals such as `__u64 test_result`, `__u64 test_result_subprog2` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/stddef.h>`, `<linux/if_ether.h>`, `<linux/ipv6.h>`, `<linux/bpf.h>`, `<linux/tcp.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`, `<bpf/bpf_tracing.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
