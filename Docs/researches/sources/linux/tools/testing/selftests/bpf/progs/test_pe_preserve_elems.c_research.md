# Research: sources/linux/tools/testing/selftests/bpf/progs/test_pe_preserve_elems.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_pe_preserve_elems.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `BPF_PROG@raw_tp/sched_switch`, `BPF_PROG@raw_tp/task_rename`; maps `array_1` (BPF_MAP_TYPE_PERF_EVENT_ARRAY; max 1; key int; value int); `array_2` (BPF_MAP_TYPE_PERF_EVENT_ARRAY; max 1; key int; value int); data types `struct bpf_perf_event_value`. The program contexts covered are traffic-control classifier/action context.

## Control Flow

Control enters through `BPF_PROG` attached at `raw_tp/sched_switch`; `BPF_PROG` attached at `raw_tp/task_rename`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`; BPF helpers `bpf_perf_event_read_value`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `array_1`, `array_2`.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `raw_tp/sched_switch`, `raw_tp/task_rename`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
