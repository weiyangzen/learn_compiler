# Research: sources/linux/tools/testing/selftests/bpf/progs/test_kfunc_dynptr_param.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_kfunc_dynptr_param.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `__msg@?lsm.s/bpf`, `BPF_PROG@lsm.s/bpf`; maps `ringbuf` (BPF_MAP_TYPE_RINGBUF; max 4096); `array_map` (BPF_MAP_TYPE_ARRAY; max 1; key __u32; value __u32); data types `struct bpf_key`, `struct bpf_dynptr`, `union bpf_attr`. The program contexts covered are LSM hook context.

## Control Flow

Control enters through `__msg` attached at `?lsm.s/bpf`; `BPF_PROG` attached at `lsm.s/bpf`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<errno.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`; local selftest headers `vmlinux.h`, `bpf_misc.h`; BPF helpers `bpf_lookup_system_key`, `bpf_key_put`, `bpf_verify_pkcs7_signature`, `bpf_get_current_pid_tgid`, `bpf_map_lookup_elem`, `bpf_dynptr_from_mem`; extern kernel symbols or kfunc declarations `__ksym`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; user space can prepopulate and inspect maps `ringbuf`, `array_map`; local include files connect this object to shared selftest fixtures.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `?lsm.s/bpf`, `lsm.s/bpf`; map creation with the declared types and sizes; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
