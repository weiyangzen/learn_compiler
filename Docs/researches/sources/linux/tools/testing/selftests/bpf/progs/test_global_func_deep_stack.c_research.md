# Research: sources/linux/tools/testing/selftests/bpf/progs/test_global_func_deep_stack.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_global_func_deep_stack.c` is a BPF selftest source whose purpose is to exercise BPF verifier handling of global subprogram calls, argument passing, stack use, and invalid call patterns. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `__msg@syscall`; key macros/constants `CAT`, `XCAT`, `F_0`, `FN`, `F_1`, `F_2`, `F_3`, `F_4`, `F_5`, `F_6`, and 28 more.

## Control Flow

Control enters through `__msg` attached at `syscall`. The entry points delegate to local helpers such as `f0`, `XCAT`, `global_func_deep_stack_success`, `global_func_deep_stack_fail` for parsing, map access, validation, or result recording. The main signal is verifier acceptance/rejection or mutation of global data visible through the skeleton.

## Dependencies

It depends on kernel/libbpf headers `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`; local selftest headers `bpf_misc.h`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Small verifier rule changes around global subprogram calls, scalar bounds, context arguments, or stack depth can change whether the program is accepted. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `syscall`.
