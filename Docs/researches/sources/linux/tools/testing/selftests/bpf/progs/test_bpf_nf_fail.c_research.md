# Research: sources/linux/tools/testing/selftests/bpf/progs/test_bpf_nf_fail.c

## Purpose

This selftest exercises BPF conntrack/netfilter kfuncs from XDP and TC contexts, including allowed state transitions and negative verifier cases for invalid conntrack object handling.

## Important APIs/Data Structures

- Functions/program labels: `alloc_release`, `insert_insert`, `lookup_insert`, `write_not_allowlisted_field`, `set_timeout_after_insert`, `set_status_after_insert`, `change_timeout_after_alloc`, `change_status_after_alloc`, `__msg`.
- BPF helpers/kfunc calls: `bpf_skb_ct_alloc`, `bpf_skb_ct_lookup`, `bpf_xdp_ct_alloc`, `bpf_xdp_ct_lookup`, `bpf_ct_insert_entry`, `bpf_ct_release`, `bpf_ct_set_timeout`, `bpf_ct_change_timeout`, `bpf_ct_set_status`, `bpf_ct_change_status`.
- Important structs/types referenced or declared include `nf_conn`, `bpf_ct_opts___local`, `__sk_buff`, `bpf_sock_tuple`, `xdp_md`.
- Compile-time configuration/macros visible in the file include `BPF_NO_KFUNC_PROTOTYPES=#include <vmlinux.h>`.

## Control Flow

- XDP and TC entry points allocate or look up conntrack entries, adjust timeout/status/NAT information, optionally insert entries, and release references on all accepted paths.
- Negative entries deliberately perform operations in the wrong state or context, such as changing inserted objects or omitting required reference discipline, to exercise verifier checks.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`, `bpf_misc.h`.
- Runtime helper/kfunc dependencies: `bpf_skb_ct_alloc`, `bpf_skb_ct_lookup`, `bpf_xdp_ct_alloc`, `bpf_xdp_ct_lookup`, `bpf_ct_insert_entry`, `bpf_ct_release`, `bpf_ct_set_timeout`, `bpf_ct_change_timeout`, `bpf_ct_set_status`, `bpf_ct_change_status`.
- Depends on networking context types and packet/socket helper availability for the declared program type.

## Integration Points

- Libbpf discovers this file through its section names: `?tc`, `?xdp`, `license`.

## Risks

- This file may be intentionally unloadable or optional; treating a verifier rejection as a regression without checking the expected selftest outcome would be wrong.
- Packet pointer invalidation after helpers such as pull/adjust operations requires revalidation before later packet access.
- Socket/conntrack references must be released on every path that acquires them.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Negative/optional-load signal: the harness is expected to assert a specific verifier message, attach failure, or optional program handling rather than simple success.
- Runtime signal: packet verdicts, socket/storage map state, helper return codes, and reference cleanup determine test success.
