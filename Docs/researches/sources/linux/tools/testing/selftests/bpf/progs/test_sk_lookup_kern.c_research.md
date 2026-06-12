# Research: sources/linux/tools/testing/selftests/bpf/progs/test_sk_lookup_kern.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_sk_lookup_kern.c` is a BPF selftest source whose purpose is to exercise sockmap, sockhash, socket lookup, or socket storage BPF program behavior. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `sk_lookup_success@?tc`, `sk_lookup_success_simple@?tc`, `err_use_after_free@?tc`, `err_modify_sk_pointer@?tc`, `err_modify_sk_or_null_pointer@?tc`, `err_no_release@?tc`, `err_release_twice@?tc`, `err_release_unchecked@?tc`, `err_no_release_subcall@?tc`; data types `struct bpf_sock_tuple`, `struct iphdr`, `struct ipv6hdr`, `struct ethhdr`, `struct bpf_sock`. The program contexts covered are traffic-control classifier/action context.

## Control Flow

Control enters through `sk_lookup_success` attached at `?tc`; `sk_lookup_success_simple` attached at `?tc`; `err_use_after_free` attached at `?tc`; `err_modify_sk_pointer` attached at `?tc`; `err_modify_sk_or_null_pointer` attached at `?tc`; `err_no_release` attached at `?tc`; `err_release_twice` attached at `?tc`; `err_release_unchecked` attached at `?tc`; plus 1 additional SEC entry points. The entry points delegate to local helpers such as `lookup_no_release` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<stddef.h>`, `<stdbool.h>`, `<string.h>`, `<linux/bpf.h>`, `<linux/if_ether.h>`, `<linux/in.h>`, `<linux/ip.h>`, `<linux/ipv6.h>`, and 5 more; BPF helpers `bpf_htons`, `bpf_sk_lookup_tcp`, `bpf_printk`, `bpf_sk_release`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading.

## Risks

Socket map state, redirect return codes, and hook type compatibility are sensitive to harness setup because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `?tc`, `?tc`, `?tc`, `?tc`, `?tc`, `?tc`, `?tc`, `?tc`, and 1 more; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
