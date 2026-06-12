# Research: sources/linux/tools/testing/selftests/bpf/progs/test_skeleton.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_skeleton.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `handler@raw_tp/sys_enter`; maps `my_map` (BPF_MAP_TYPE_ARRAY; max 1; key int; value struct my_value); data types `struct s`, `struct my_value`; key macros/constants `__read_mostly`.

## Control Flow

Control enters through `handler` attached at `raw_tp/sys_enter`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<stdbool.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`; BPF helpers `bpf_map_update_elem`; extern kernel symbols or kfunc declarations `__kconfig`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `my_map`.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `raw_tp/sys_enter`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
