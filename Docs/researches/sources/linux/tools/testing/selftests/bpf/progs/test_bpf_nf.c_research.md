# Research: sources/linux/tools/testing/selftests/bpf/progs/test_bpf_nf.c

## Purpose

This selftest exercises BPF conntrack/netfilter kfuncs from XDP and TC contexts, including allowed state transitions and negative verifier cases for invalid conntrack object handling.

## Important APIs/Data Structures

- Functions/program labels: `nf_ct_test`, `nf_ct_opts_new_test`, `nf_xdp_ct_test`, `nf_skb_ct_test`.
- BPF helpers/kfunc calls: `bpf_xdp_ct_alloc`, `bpf_xdp_ct_lookup`, `bpf_skb_ct_alloc`, `bpf_skb_ct_lookup`, `bpf_ct_insert_entry`, `bpf_ct_release`, `bpf_ct_set_timeout`, `bpf_ct_change_timeout`, `bpf_ct_set_status`, `bpf_ct_change_status`, `bpf_ct_set_nat_info`, `bpf_get_prandom_u32`, `bpf_htons`, `bpf_jiffies64`.
- Important structs/types referenced or declared include `nf_conn`, `bpf_ct_opts___local`, `bpf_ct_opts___new`, `xdp_md`, `bpf_sock_tuple`, `__sk_buff`, `nf_conntrack_tuple`.
- Compile-time configuration/macros visible in the file include `BPF_NO_KFUNC_PROTOTYPES=#include <vmlinux.h>`, `EAFNOSUPPORT=97`, `EPROTO=71`, `ENONET=64`, `EINVAL=22`, `ENOENT=2`, `NF_CT_ZONE_DIR_ORIG=(1 << IP_CT_DIR_ORIGINAL)`, `NF_CT_ZONE_DIR_REPL=(1 << IP_CT_DIR_REPLY)`.

## Control Flow

- XDP and TC entry points allocate or look up conntrack entries, adjust timeout/status/NAT information, optionally insert entries, and release references on all accepted paths.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`.
- Runtime helper/kfunc dependencies: `bpf_xdp_ct_alloc`, `bpf_xdp_ct_lookup`, `bpf_skb_ct_alloc`, `bpf_skb_ct_lookup`, `bpf_ct_insert_entry`, `bpf_ct_release`, `bpf_ct_set_timeout`, `bpf_ct_change_timeout`, `bpf_ct_set_status`, `bpf_ct_change_status`, `bpf_ct_set_nat_info`, `bpf_get_prandom_u32`, `bpf_htons`, `bpf_jiffies64`.
- Depends on networking context types and packet/socket helper availability for the declared program type.

## Integration Points

- Libbpf discovers this file through its section names: `xdp`, `tc`, `license`.

## Risks

- Packet pointer invalidation after helpers such as pull/adjust operations requires revalidation before later packet access.
- Socket/conntrack references must be released on every path that acquires them.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: packet verdicts, socket/storage map state, helper return codes, and reference cleanup determine test success.
