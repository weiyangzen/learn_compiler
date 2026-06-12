# Research: sources/linux/tools/testing/selftests/bpf/progs/test_global_func_ctx_args.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/progs/test_global_func_ctx_args.c` is a BPF selftest source whose purpose is to exercise BPF verifier handling of global subprogram calls, argument passing, stack use, and invalid call patterns. It is part of the Linux BPF selftest program corpus, so its value is in the specific verifier, helper, loader, or runtime behavior it encodes rather than in reusable production functionality.

## Important APIs/Data Structures

Important APIs and data structures include entry programs `__log_level@?raw_tp`, `__log_level@?perf_event`, `__log_level@?kprobe`; data types `struct type`, `struct bpf_user_pt_regs_t`, `struct hack`, `struct types`, `struct pt_regs`, `struct bpf_raw_tracepoint_args`, `struct bpf_perf_event_data`, `struct my_struct`, `typedef t`; key macros/constants `pt_regs_struct_t`. The program contexts covered are kprobe context, perf event context.

## Control Flow

Control enters through `__log_level` attached at `?raw_tp`; `__log_level` attached at `?perf_event`; `__log_level` attached at `?kprobe`. The entry points delegate to local helpers such as `kprobe_typedef_ctx`, `kprobe_resolved_ctx`, `kprobe_workaround_ctx`, `raw_tp_ctx`, `raw_tp_writable_ctx`, `perf_event_ctx`, `arg_tag_ctx_raw_tp`, `arg_tag_ctx_perf`, and 1 more for parsing, map access, validation, or result recording. Kernel helper calls provide the observable side effects and verifier-sensitive operations.

## Dependencies

It depends on kernel/libbpf headers `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_core_read.h>`; local selftest headers `vmlinux.h`, `bpf_misc.h`; BPF helpers `bpf_get_stack`.

## Integration Points

## Integration points
libbpf discovers the `SEC()` sections and exposes them through the generated skeleton or direct object loading; local include files connect this object to shared selftest fixtures.

## Risks

Small verifier rule changes around global subprogram calls, scalar bounds, context arguments, or stack depth can change whether the program is accepted. Because this is under `tools/testing/selftests/bpf/progs`, build failures usually indicate compiler, libbpf, or verifier contract drift rather than standalone application bugs.

## Test/Build Signals

Signals include successful clang/LLVM BPF compilation and libbpf object loading by the matching selftest harness; expected attachment or test-run behavior for sections `?raw_tp`, `?perf_event`, `?kprobe`; CO-RE/BTF relocations resolving to the expected booleans, sizes, or field offsets; helper return values and side effects matching assertions in user space; GPL license metadata enabling GPL-only helpers where used.
