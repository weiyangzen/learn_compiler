# Research: sources/linux/tools/testing/selftests/bpf/progs/test_parse_tcp_hdr_opt_dynptr.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_parse_tcp_hdr_opt_dynptr.c` is a BPF selftest source whose purpose is to serve as a focused BPF selftest program for verifier, helper, or libbpf behavior covered by its harness. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `xdp_ingress_v6@xdp`; data types `struct bpf_dynptr`, `struct tcphdr`, `struct ethhdr`, `struct ipv6hdr`. The program contexts covered are XDP packet-processing context.

## Control Flow

Control enters through `xdp_ingress_v6` attached at `xdp`. The entry points delegate to local helpers such as `parse_hdr_opt` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<linux/tcp.h>`, `<stdbool.h>`, `<linux/ipv6.h>`, `<linux/if_ether.h>`; local selftest headers `test_tcp_hdr_options.h`, `bpf_kfuncs.h`; BPF helpers `bpf_dynptr_slice`, `bpf_dynptr_from_xdp`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Packet parsing must keep every header access guarded by `data_end` checks because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `xdp`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
