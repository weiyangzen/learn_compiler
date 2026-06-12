# Research: sources/linux/tools/testing/selftests/bpf/progs/test_lwt_redirect.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_lwt_redirect.c` is a BPF selftest source whose purpose is to exercise lightweight tunnel or SRv6 BPF hook behavior on packet metadata and encapsulation paths. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `test_lwt_redirect_in@redir_ingress`, `test_lwt_redirect_out@redir_egress`, `test_lwt_redirect_out_nomac@redir_egress_nomac`, `test_lwt_redirect_in_nomac@redir_ingress_nomac`; data types `struct iphdr`.

## Control Flow

Control enters through `test_lwt_redirect_in` attached at `redir_ingress`; `test_lwt_redirect_out` attached at `redir_egress`; `test_lwt_redirect_out_nomac` attached at `redir_egress_nomac`; `test_lwt_redirect_in_nomac` attached at `redir_ingress_nomac`. The entry points delegate to local helpers such as `prepend_dummy_mac`, `get_redirect_target` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<bpf/bpf_endian.h>`, `<bpf/bpf_helpers.h>`, `<linux/ip.h>`, `<linux/if_ether.h>`; BPF helpers `bpf_skb_change_head`, `bpf_skb_store_bytes`, `bpf_ntohl`, `bpf_redirect`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `redir_ingress`, `redir_egress`, `redir_egress_nomac`, `redir_ingress_nomac`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
