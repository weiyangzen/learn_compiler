# Research: sources/linux/tools/testing/selftests/bpf/progs/test_perf_branches.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_perf_branches.c` is a BPF selftest source whose purpose is to exercise stack capture or perf-event oriented BPF helper behavior. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `perf_branches@perf_event`. The program contexts covered are perf event context.

## Control Flow

Control enters through `perf_branches` attached at `perf_event`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<stddef.h>`, `<linux/ptrace.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`; BPF helpers `bpf_read_branch_records`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `perf_event`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
