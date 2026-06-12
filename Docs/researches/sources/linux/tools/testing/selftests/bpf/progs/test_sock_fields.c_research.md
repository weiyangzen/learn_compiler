# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sock_fields.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_sock_fields.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `egress_read_sock_fields@cgroup_skb/egress`, `ingress_read_sock_fields@cgroup_skb/ingress`, `read_sk_dst_port@cgroup_skb/egress`; maps `linum_map` (BPF_MAP_TYPE_ARRAY; max __NR_BPF_LINUM_ARRAY_IDX; key __u32; value __u32); `sk_pkt_out_cnt` (BPF_MAP_TYPE_SK_STORAGE; key int; value struct bpf_spinlock_cnt); `sk_pkt_out_cnt10` (BPF_MAP_TYPE_SK_STORAGE; key int; value struct bpf_spinlock_cnt); data types `enum bpf_linum_array_idx`, `struct bpf_spinlock_cnt`, `struct bpf_spin_lock`, `struct tcp_sock`, `struct bpf_tcp_sock`, `struct sockaddr_in6`, `struct bpf_sock`; key macros/constants `CG_OK`, `RET_LOG`. The program contexts covered are cgroup hook context.

## Control Flow

Control enters through `egress_read_sock_fields` attached at `cgroup_skb/egress`; `ingress_read_sock_fields` attached at `cgroup_skb/ingress`; `read_sk_dst_port` attached at `cgroup_skb/egress`. The entry points delegate to local helpers such as `is_loopback6`, `skcpy`, `tpcpy`, `sk_dst_port__load_word`, `sk_dst_port__load_half`, `sk_dst_port__load_byte` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<netinet/in.h>`, `<stdbool.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`; BPF helpers `bpf_htonl`, `bpf_map_update_elem`, `bpf_ntohs`, `bpf_sk_fullsock`, `bpf_tcp_sock`, `bpf_skc_to_tcp_sock`, `bpf_sk_cgroup_id`, `bpf_sk_ancestor_cgroup_id`, `bpf_sk_storage_get`, `bpf_spin_lock`, `bpf_spin_unlock`, `bpf_htons`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `linum_map`, `sk_pkt_out_cnt`, `sk_pkt_out_cnt10`.

## Risks

Socket map state, redirect return codes, and hook type compatibility are sensitive to harness setup. Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `cgroup_skb/egress`, `cgroup_skb/ingress`, `cgroup_skb/egress`; map creation with the declared types and sizes; CO-RE/BTF relocations resolving to the expected booleans, sizes, or field offsets; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
