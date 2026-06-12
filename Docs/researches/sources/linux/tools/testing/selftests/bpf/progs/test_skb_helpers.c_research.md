# Research: sources/linux/tools/testing/selftests/bpf/progs/test_skb_helpers.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_skb_helpers.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `test_skb_helpers@tc`; maps `cgroup_map` (BPF_MAP_TYPE_CGROUP_ARRAY; max 1; key u32; value u32); data types `struct task_struct`; key macros/constants `TEST_COMM_LEN`. The program contexts covered are traffic-control classifier/action context.

## Control Flow

Control enters through `test_skb_helpers` attached at `tc`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`, `<bpf/bpf_endian.h>`; local selftest headers `vmlinux.h`; BPF helpers `bpf_get_current_task`, `bpf_probe_read_kernel`, `bpf_probe_read_kernel_str`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `cgroup_map`; local include files connect this object to shared selftest fixtures.

## Risks

Packet parsing must keep every header access guarded by `data_end` checks. Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior helper availability and pointer provenance rules vary by program type. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tc`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
