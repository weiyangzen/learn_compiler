# Research: sources/linux/tools/testing/selftests/bpf/progs/test_seg6_loop.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_seg6_loop.c` is a BPF selftest source whose purpose is to exercise lightweight tunnel or SRv6 BPF hook behavior on packet metadata and encapsulation paths. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `__add_egr_x@lwt_seg6local`; data types `struct ip6_t`, `struct ip6_addr_t`, `struct ip6_srh_t`, `struct sr6_tlv_t`; key macros/constants `cursor_advance`, `SR6_FLAG_ALERT`, `BPF_PACKET_HEADER`. The program contexts covered are lightweight tunnel hook context.

## Control Flow

Control enters through `__add_egr_x` attached at `lwt_seg6local`. The entry points delegate to local helpers such as `update_tlv_pad`, `is_valid_tlv_boundary`, `add_tlv` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<stddef.h>`, `<inttypes.h>`, `<errno.h>`, `<linux/seg6_local.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`; local selftest headers `bpf_compiler.h`; BPF helpers `bpf_lwt_seg6_adjust_srh`, `bpf_lwt_seg6_store_bytes`, `bpf_skb_load_bytes`, `bpf_cpu_to_be64`, `bpf_lwt_seg6_action`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `lwt_seg6local`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
