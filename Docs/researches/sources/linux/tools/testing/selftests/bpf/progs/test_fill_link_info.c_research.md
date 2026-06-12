# Research: sources/linux/tools/testing/selftests/bpf/progs/test_fill_link_info.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_fill_link_info.c` is a BPF selftest source whose purpose is to serve as a focused BPF selftest program for verifier, helper, or libbpf behavior covered by its harness. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `BPF_PROG@kprobe`, `BPF_PROG@uprobe`, `BPF_PROG@tracepoint`, `event_run@perf_event`, `BPF_PROG@kprobe.multi`, `BPF_PROG@uprobe.multi`. The program contexts covered are kprobe context, tracepoint context, perf event context.

## Control Flow

Control enters through `BPF_PROG` attached at `kprobe`; `BPF_PROG` attached at `uprobe`; `BPF_PROG` attached at `tracepoint`; `event_run` attached at `perf_event`; `BPF_PROG` attached at `kprobe.multi`; `BPF_PROG` attached at `uprobe.multi`. The entry points delegate to local helpers such as `unused` for parsing, map access, validation, or result recording. The main signal is verifier acceptance/rejection or mutation of global data visible through the skeleton.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_tracing.h>`, `<stdbool.h>`; local selftest headers `vmlinux.h`; extern kernel symbols or kfunc declarations `__weak`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `kprobe`, `uprobe`, `tracepoint`, `perf_event`, `kprobe.multi`, `uprobe.multi`; GPL license metadata enabling GPL-only helpers where used.
