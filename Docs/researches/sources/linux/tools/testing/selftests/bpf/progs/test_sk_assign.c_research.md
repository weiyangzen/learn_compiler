# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sk_assign.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_sk_assign.c` is a BPF selftest source whose purpose is to exercise sockmap, sockhash, socket lookup, or socket storage BPF program behavior. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `bpf_sk_assign_test@tc`; maps `server_map` (BPF_MAP_TYPE_SOCKMAP; max 1; key int; value __u64); data types `struct bpf_elf_map`, `struct bpf_sock_tuple`, `struct ethhdr`, `struct iphdr`, `struct ipv6hdr`, `struct bpf_sock`; key macros/constants `PIN_GLOBAL_NS`. The program contexts covered are traffic-control classifier/action context.

## Control Flow

Control enters through `bpf_sk_assign_test` attached at `tc`. The entry points delegate to local helpers such as `get_tuple`, `handle_udp`, `handle_tcp` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<stddef.h>`, `<stdbool.h>`, `<string.h>`, `<linux/bpf.h>`, `<linux/if_ether.h>`, `<linux/in.h>`, `<linux/ip.h>`, `<linux/ipv6.h>`, and 5 more; local selftest headers `bpf_misc.h`; BPF helpers `bpf_htons`, `bpf_sk_lookup_udp`, `bpf_map_lookup_elem`, `bpf_sk_assign`, `bpf_sk_release`, `bpf_skc_lookup_tcp`, `bpf_sk_assign_test`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `server_map`; local include files connect this object to shared selftest fixtures.

## Risks

Socket map state, redirect return codes, and hook type compatibility are sensitive to harness setup. Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tc`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
