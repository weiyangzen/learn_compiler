# Research: sources/linux/tools/testing/selftests/bpf/progs/test_kfunc_param_nullable.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_kfunc_param_nullable.c` is a BPF selftest source whose purpose is to exercise verifier and runtime handling for BPF kfunc calls and parameter constraints. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `kfunc_dynptr_nullable_test1@tc`, `kfunc_dynptr_nullable_test2@tc`, `__msg@tc`; data types `struct bpf_dynptr`. The program contexts covered are traffic-control classifier/action context.

## Control Flow

Control enters through `kfunc_dynptr_nullable_test1` attached at `tc`; `kfunc_dynptr_nullable_test2` attached at `tc`; `__msg` attached at `tc`. The entry points delegate to local helpers such as `kfunc_dynptr_nullable_test3` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<vmlinux.h>`, `<bpf/bpf_helpers.h>`; local selftest headers `bpf_misc.h`, `bpf_kfuncs.h`, `../test_kmods/bpf_testmod_kfunc.h`; BPF helpers `bpf_dynptr_from_skb`, `bpf_kfunc_dynptr_test`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tc`, `tc`, `tc`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
