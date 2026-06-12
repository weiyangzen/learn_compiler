# Research: sources/linux/tools/testing/selftests/bpf/progs/test_skmsg_load_helpers.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_skmsg_load_helpers.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `prog_msg_verdict@sk_msg`, `prog_msg_verdict_clone@sk_msg`, `prog_msg_verdict_clone2@sk_msg`, `prog_skb_verdict@sk_skb/stream_verdict`; maps `sock_map` (BPF_MAP_TYPE_SOCKMAP; max 2; key __u32; value __u64); `sock_hash` (BPF_MAP_TYPE_SOCKHASH; max 2; key __u32; value __u64); `socket_storage` (BPF_MAP_TYPE_SK_STORAGE; key __u32; value __u64); data types `struct task_struct`. The program contexts covered are SK_MSG verdict context, sockmap/SK_SKB stream context.

## Control Flow

Control enters through `prog_msg_verdict` attached at `sk_msg`; `prog_msg_verdict_clone` attached at `sk_msg`; `prog_msg_verdict_clone2` attached at `sk_msg`; `prog_skb_verdict` attached at `sk_skb/stream_verdict`. The entry points delegate to local helpers such as `prog_msg_verdict_common` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`; local selftest headers `vmlinux.h`; BPF helpers `bpf_get_current_task`, `bpf_get_current_pid_tgid`, `bpf_sk_storage_get`, `bpf_probe_read_kernel`, `bpf_sk_storage_delete`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `sock_map`, `sock_hash`, `socket_storage`; local include files connect this object to shared selftest fixtures.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior helper availability and pointer provenance rules vary by program type. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `sk_msg`, `sk_msg`, `sk_msg`, `sk_skb/stream_verdict`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
