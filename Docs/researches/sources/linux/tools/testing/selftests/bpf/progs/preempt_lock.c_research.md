# Research: sources/linux/tools/testing/selftests/bpf/progs/preempt_lock.c

## Purpose

`preempt_lock.c` is a preemption lock verifier coverage file in the BPF selftests. It builds BPF bytecode for `?tc`, `?syscall` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `?tc`, `?syscall`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `preempt_lock_missing_1`, `preempt_lock_missing_2`, `preempt_lock_missing_3`, `preempt_lock_missing_3_minus_2`, `preempt_disable`, `preempt_enable`, `preempt_lock_missing_1_subprog`, `preempt_lock_missing_2_subprog`, `preempt_lock_missing_2_minus_1_subprog`, `preempt_balance_subprog`, `preempt_sleepable_helper`, `preempt_sleepable_kfunc`, plus 4 more.
- Local types: none declared in this file.

## Control Flow

At runtime the loader attaches the program sections (`?tc`, `?syscall`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. Optional sections prefixed with `?` are expected to be load-tested for either success or verifier rejection depending on the subtest. The main helper path includes `bpf_copy_from_user_str`, `bpf_preempt_disable`, `bpf_preempt_enable`, `bpf_guard_preempt`, `bpf_copy_from_user`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf_misc.h`, `bpf_experimental.h`.
- BPF helpers/kfunc-style calls: `bpf_copy_from_user_str`, `bpf_preempt_disable`, `bpf_preempt_enable`, `bpf_guard_preempt`, `bpf_copy_from_user`, `bpf_printk`.
- It also depends on experimental BPF kfunc support for typed kernel objects, collection nodes, or lock primitives.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`?tc`, `?syscall`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Several paths are intentionally negative verifier cases; making them load successfully, or changing the expected diagnostic, can hide verifier regressions.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Verifier signal: expected-failure programs should fail with the annotated message or expected rejection path, while success companions continue to load.
