# Research: sources/linux/tools/testing/selftests/bpf/progs/test_lwt_seg6local.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_lwt_seg6local.c` is a BPF selftest source whose purpose is to exercise lightweight tunnel or SRv6 BPF hook behavior on packet metadata and encapsulation paths. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `__encap_srh@encap_srh`, `__add_egr_x@add_egr_x`, `__pop_egr@pop_egr`, `__inspect_t@inspect_t`; data types `struct ip6_t`, `struct ip6_addr_t`, `struct ip6_srh_t`, `struct sr6_tlv_t`; key macros/constants `cursor_advance`, `SR6_FLAG_ALERT`, `BPF_PACKET_HEADER`.

## Control Flow

Control enters through `__encap_srh` attached at `encap_srh`; `__add_egr_x` attached at `add_egr_x`; `__pop_egr` attached at `pop_egr`; `__inspect_t` attached at `inspect_t`. The entry points delegate to local helpers such as `update_tlv_pad`, `is_valid_tlv_boundary`, `add_tlv`, `delete_tlv`, `has_egr_tlv` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<stddef.h>`, `<inttypes.h>`, `<errno.h>`, `<linux/seg6_local.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`; local selftest headers `bpf_compiler.h`; BPF helpers `bpf_lwt_seg6_adjust_srh`, `bpf_lwt_seg6_store_bytes`, `bpf_skb_load_bytes`, `bpf_be64_to_cpu`, `bpf_cpu_to_be64`, `bpf_lwt_push_encap`, `bpf_lwt_seg6_action`, `bpf_htons`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `encap_srh`, `add_egr_x`, `pop_egr`, `inspect_t`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
