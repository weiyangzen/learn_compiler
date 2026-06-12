# Research: sources/linux/tools/testing/selftests/bpf/progs/test_overhead.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_overhead.c` is a BPF selftest source whose purpose is to serve as a focused BPF selftest program for verifier, helper, or libbpf behavior covered by its harness. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `BPF_KPROBE@kprobe/__set_task_comm`, `BPF_KRETPROBE@kretprobe/__set_task_comm`, `prog3@raw_tp/task_rename`, `BPF_PROG@fentry/__set_task_comm`, `BPF_PROG@fexit/__set_task_comm`; data types `struct task_struct`, `struct bpf_raw_tracepoint_args`. The program contexts covered are kprobe context, kretprobe context, fentry trampoline context, fexit trampoline context.

## Control Flow

Control enters through `BPF_KPROBE` attached at `kprobe/__set_task_comm`; `BPF_KRETPROBE` attached at `kretprobe/__set_task_comm`; `prog3` attached at `raw_tp/task_rename`; `BPF_PROG` attached at `fentry/__set_task_comm`; `BPF_PROG` attached at `fexit/__set_task_comm`. The main signal is verifier acceptance/rejection or mutation of global data visible through the skeleton.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`; local selftest headers `vmlinux.h`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `kprobe/__set_task_comm`, `kretprobe/__set_task_comm`, `raw_tp/task_rename`, `fentry/__set_task_comm`, `fexit/__set_task_comm`; GPL license metadata enabling GPL-only helpers where used.
