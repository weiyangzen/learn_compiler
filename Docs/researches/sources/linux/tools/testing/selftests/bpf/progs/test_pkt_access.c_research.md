# Research: sources/linux/tools/testing/selftests/bpf/progs/test_pkt_access.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_pkt_access.c` is a BPF selftest source whose purpose is to exercise verifier-safe context and packet metadata access patterns. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `test_pkt_access@tc`; data types `struct tcphdr`, `struct ethhdr`, `struct ipv6hdr`, `struct iphdr`; key macros/constants `MAX_STACK`. The program contexts covered are traffic-control classifier/action context.

## Control Flow

Control enters through `test_pkt_access` attached at `tc`. The entry points delegate to local helpers such as `test_pkt_access_subprog1`, `test_pkt_access_subprog2`, `get_skb_len`, `get_constant`, `get_skb_ifindex`, `test_pkt_access_subprog3`, `test_pkt_write_access_subprog` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<stddef.h>`, `<string.h>`, `<linux/bpf.h>`, `<linux/if_ether.h>`, `<linux/if_packet.h>`, `<linux/ip.h>`, `<linux/ipv6.h>`, `<linux/in.h>`, and 4 more; local selftest headers `bpf_misc.h`; BPF helpers `bpf_htons`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Packet parsing must keep every header access guarded by `data_end` checks because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tc`; helper return values and side effects matching assertions in user space.
