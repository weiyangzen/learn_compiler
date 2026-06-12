# Research: sources/linux/tools/testing/selftests/bpf/progs/test_ctx.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_ctx.c` is a BPF selftest source whose purpose is to exercise verifier-safe context and packet metadata access patterns. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `trigger_all_contexts@syscall`, `BPF_PROG@fentry/bpf_testmod_test_hardirq_fn`, `BPF_PROG@fentry/bpf_testmod_test_softirq_fn`. The program contexts covered are fentry trampoline context.

## Control Flow

Control enters through `trigger_all_contexts` attached at `syscall`; `BPF_PROG` attached at `fentry/bpf_testmod_test_hardirq_fn`; `BPF_PROG` attached at `fentry/bpf_testmod_test_softirq_fn`. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`; local selftest headers `vmlinux.h`, `bpf_experimental.h`; BPF helpers `bpf_kfunc_trigger_ctx_check`, `bpf_in_task`, `bpf_in_hardirq`, `bpf_in_serving_softirq`; extern kernel symbols or kfunc declarations `__ksym`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `syscall`, `fentry/bpf_testmod_test_hardirq_fn`, `fentry/bpf_testmod_test_softirq_fn`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
