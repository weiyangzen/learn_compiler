# Research: sources/linux/tools/testing/selftests/bpf/progs/test_lwt_ip_encap.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_lwt_ip_encap.c` is a BPF selftest source whose purpose is to exercise lightweight tunnel or SRv6 BPF hook behavior on packet metadata and encapsulation paths. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `bpf_lwt_encap_gre@encap_gre`, `bpf_lwt_encap_gre6@encap_gre6`; data types `struct grehdr`, `struct encap_hdr`, `struct iphdr`, `struct ipv6hdr`.

## Control Flow

Control enters through `bpf_lwt_encap_gre` attached at `encap_gre`; `bpf_lwt_encap_gre6` attached at `encap_gre6`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<stddef.h>`, `<string.h>`, `<linux/bpf.h>`, `<linux/ip.h>`, `<linux/ipv6.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`; BPF helpers `bpf_lwt_encap_gre`, `bpf_htons`, `bpf_lwt_push_encap`, `bpf_lwt_encap_gre6`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `encap_gre`, `encap_gre6`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
