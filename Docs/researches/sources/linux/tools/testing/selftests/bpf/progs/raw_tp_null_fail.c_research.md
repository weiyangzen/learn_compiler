# Research: sources/linux/tools/testing/selftests/bpf/progs/raw_tp_null_fail.c

## Purpose

`raw_tp_null_fail.c` is a raw tracepoint nullability verifier coverage file in the BPF selftests. It builds BPF bytecode for `tp_btf/bpf_testmod_test_raw_tp_null_tp`, `tp_btf/sched_pi_setprio` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `tp_btf/bpf_testmod_test_raw_tp_null_tp`, `tp_btf/sched_pi_setprio`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `test_raw_tp_null_bpf_testmod_test_raw_tp_null_arg_1`, `test_raw_tp_null_sched_pi_setprio_arg_2`.
- Local types: none declared in this file.

## Control Flow

At runtime the loader attaches the program sections (`tp_btf/bpf_testmod_test_raw_tp_null_tp`, `tp_btf/sched_pi_setprio`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf_misc.h`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`tp_btf/bpf_testmod_test_raw_tp_null_tp`, `tp_btf/sched_pi_setprio`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Several paths are intentionally negative verifier cases; making them load successfully, or changing the expected diagnostic, can hide verifier regressions.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Verifier signal: expected-failure programs should fail with the annotated message or expected rejection path, while success companions continue to load.
