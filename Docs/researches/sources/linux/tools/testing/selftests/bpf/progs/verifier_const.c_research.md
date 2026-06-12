# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_const.c

## Purpose
This file tests that verifier constness is preserved for global data sections passed to helpers that may write through pointer arguments. It distinguishes read-only `.rodata` from writable `.bss` and `.data` storage for `bpf_strtol`, `bpf_check_mtu`, and indirect helper writes.

## Important APIs/Data Structures
It defines `foo` as `const volatile`, `bar` as writable zero-initialized data, and `bart` as writable initialized data. Programs use `bpf_strtol`, `bpf_check_mtu`, `bpf_copy_from_user`, and `bpf_get_prandom_u32`, with one LSM test declared through `BPF_PROG`.

## Control Flow
The tc ingress tests pass pointers to each global object into helpers that write numeric results. Read-only pointers are expected to fail with "write into map forbidden", while writable globals are accepted. Later helper wrappers perform fixed and dynamic writes to `foo`, including a variable length path from an LSM hook.

## Dependencies
The source depends on `vmlinux.h`, libbpf helper and tracing headers, and `bpf_misc.h`. It relies on libbpf's mapping of global variables into read-only, data, and bss maps and on verifier helper argument metadata for writable memory.

## Integration Points
Sections `tc/ingress` and `lsm.s/bprm_committed_creds` connect these programs to the selftest harness. The annotations encode both acceptance and rejection expectations for helper write access into global-data backing maps.

## Risks
Because the test intentionally casts away constness, compiler optimization or global-data section changes can hide the intended verifier path. Diagnostic strings around read-only map writes are a stable part of the harness expectation and can break on verifier wording changes.

## Test/Build Signals
Successful build requires BTF-backed global variables and helper prototypes. The expected verifier outcome is rejection for `.rodata` writes and success for `.bss`/`.data` writes, including variable-length helper writes into read-only global data being rejected.
