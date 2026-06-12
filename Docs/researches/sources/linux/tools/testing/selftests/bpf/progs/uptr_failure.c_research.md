# Research: sources/linux/tools/testing/selftests/bpf/progs/uptr_failure.c

## Purpose
This verifier-negative file tests restrictions on user-pointer (`uptr`) fields in BPF map values and allocated objects. It ensures direct stores, missing null checks, invalid exchanges, and object allocation misuse are rejected.

## Important APIs and Data Structures
The `datamap` map stores structures from `uptr_test_common.h` containing uptr and kptr-style fields. Programs are annotated with `__failure` and expected messages such as `store to uptr disallowed`, `invalid mem access`, and `doesn't point to kptr`. Helpers include `bpf_task_storage_get`, `bpf_get_current_task_btf`, `bpf_kptr_xchg`, `bpf_obj_new`, and `bpf_obj_drop`.

## Control Flow
Each syscall program performs one invalid pattern: writing an uptr directly, writing a nested uptr, dereferencing without null checking, exchanging the wrong pointer class, or allocating/dropping objects incorrectly. The verifier should reject each program before runtime.

## Dependencies
The file depends on experimental BPF kptr/uptr support, `uptr_test_common.h`, and verifier annotation macros from `bpf_misc.h`.

## Integration Points
The verifier selftest runner loads each optional syscall section and checks that the embedded failure annotation matches the verifier result.

## Risks
These tests are tightly coupled to verifier diagnostics. Message wording changes can break the selftest even when enforcement remains correct.

## Test/Build Signals
Expected signals are successful compilation and verifier rejection for each annotated invalid pattern.
