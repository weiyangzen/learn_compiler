# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sk_lookup.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_sk_lookup.c` is a BPF selftest source whose purpose is to exercise sockmap, sockhash, socket lookup, or socket storage BPF program behavior. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `lookup_pass@sk_lookup`, `lookup_drop@sk_lookup`, `check_ifindex@sk_lookup`, `reuseport_pass@sk_reuseport`, `reuseport_drop@sk_reuseport`, `redir_port@sk_lookup`, `redir_ip4@sk_lookup`, `redir_ip6@sk_lookup`, `select_sock_a@sk_lookup`, `select_sock_a_no_reuseport@sk_lookup`, and 13 more; maps `redir_map` (BPF_MAP_TYPE_SOCKMAP; max MAX_SOCKS; key __u32; value __u64); `run_map` (BPF_MAP_TYPE_ARRAY; max 2; key int; value int); data types `struct bpf_sk_lookup`, `struct bpf_sock`; key macros/constants `IP4`, `IP6`, `LSE_INDEX`, `LSB`, `LSW`, `MAX_SOCKS`. The program contexts covered are socket lookup context, SO_REUSEPORT selection context.

## Control Flow

Control enters through `lookup_pass` attached at `sk_lookup`; `lookup_drop` attached at `sk_lookup`; `check_ifindex` attached at `sk_lookup`; `reuseport_pass` attached at `sk_reuseport`; `reuseport_drop` attached at `sk_reuseport`; `redir_port` attached at `sk_lookup`; `redir_ip4` attached at `sk_lookup`; `redir_ip6` attached at `sk_lookup`; plus 15 additional SEC entry points. The entry points delegate to local helpers such as `select_server_a` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<errno.h>`, `<stdbool.h>`, `<stddef.h>`, `<linux/bpf.h>`, `<linux/in.h>`, `<sys/socket.h>`, `<bpf/bpf_endian.h>`, `<bpf/bpf_helpers.h>`; BPF helpers `bpf_htonl`, `bpf_htons`, `bpf_map_lookup_elem`, `bpf_sk_assign`, `bpf_sk_release`, `bpf_sk_select_reuseport`, `bpf_printk`, `bpf_map_update_elem`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `redir_map`, `run_map`.

## Risks

Socket map state, redirect return codes, and hook type compatibility are sensitive to harness setup. Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `sk_lookup`, `sk_lookup`, `sk_lookup`, `sk_reuseport`, `sk_reuseport`, `sk_lookup`, `sk_lookup`, `sk_lookup`, and 15 more; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
