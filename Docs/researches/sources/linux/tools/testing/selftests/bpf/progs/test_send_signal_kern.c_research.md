# Research: sources/linux/tools/testing/selftests/bpf/progs/test_send_signal_kern.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_send_signal_kern.c` is a BPF selftest source whose purpose is to serve as a focused BPF selftest program for verifier, helper, or libbpf behavior covered by its harness. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `send_signal_tp@tracepoint/syscalls/sys_enter_nanosleep`, `send_signal_tp_sched@tracepoint/sched/sched_switch`, `send_signal_perf@perf_event`; data types `struct task_struct`, `enum pid_type`. The program contexts covered are tracepoint context, traffic-control classifier/action context, perf event context.

## Control Flow

Control enters through `send_signal_tp` attached at `tracepoint/syscalls/sys_enter_nanosleep`; `send_signal_tp_sched` attached at `tracepoint/sched/sched_switch`; `send_signal_perf` attached at `perf_event`. The entry points delegate to local helpers such as `bpf_task_release`, `bpf_send_signal_task`, `bpf_send_signal_test` for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<vmlinux.h>`, `<linux/version.h>`, `<bpf/bpf_helpers.h>`; BPF helpers `bpf_task_from_pid`, `bpf_task_release`, `bpf_send_signal_task`, `bpf_send_signal_test`, `bpf_get_current_pid_tgid`, `bpf_send_signal_thread`, `bpf_send_signal`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading.

## Risks

The main risk is that this fixture encodes exact verifier, helper, or loader semantics, so otherwise harmless source changes can invalidate the expected selftest outcome. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `tracepoint/syscalls/sys_enter_nanosleep`, `tracepoint/sched/sched_switch`, `perf_event`; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
