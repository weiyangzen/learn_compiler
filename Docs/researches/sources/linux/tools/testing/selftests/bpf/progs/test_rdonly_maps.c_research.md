# Research: sources/linux/tools/testing/selftests/bpf/progs/test_rdonly_maps.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_rdonly_maps.c` is a BPF selftest source whose purpose is to exercise BPF map declaration, lookup, update, deletion, pinning, locking, mmap, or initialization semantics. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `skip_loop@raw_tracepoint/sys_enter:skip_loop`, `part_loop@raw_tracepoint/sys_enter:part_loop`, `full_loop@raw_tracepoint/sys_enter:full_loop`; data types `struct pt_regs`. The program contexts covered are raw tracepoint context, tracepoint context.

## Control Flow

Control enters through `skip_loop` attached at `raw_tracepoint/sys_enter:skip_loop`; `part_loop` attached at `raw_tracepoint/sys_enter:part_loop`; `full_loop` attached at `raw_tracepoint/sys_enter:full_loop`. The main signal is verifier acceptance/rejection or mutation of global data visible through the skeleton.

## Dependencies

It depends on kernel/libbpf headers `<linux/ptrace.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`; local selftest headers `bpf_misc.h`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Map definition flags, key/value sizes, and update/delete ordering are part of the expected behavior. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `raw_tracepoint/sys_enter:skip_loop`, `raw_tracepoint/sys_enter:part_loop`, `raw_tracepoint/sys_enter:full_loop`; GPL license metadata enabling GPL-only helpers where used.
