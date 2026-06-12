# Research: sources/linux/tools/testing/selftests/bpf/progs/raw_tp_null.c

## Purpose

`raw_tp_null.c` is a raw tracepoint nullability verifier coverage file in the BPF selftests. It builds BPF bytecode for `tp_btf/bpf_testmod_test_raw_tp_null_tp` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `tp_btf/bpf_testmod_test_raw_tp_null_tp`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `BPF_PROG`, `test_raw_tp_null`.
- Local types: none declared in this file.
- Observable globals: `tid`, `i`.

## Control Flow

At runtime the loader attaches the program sections (`tp_btf/bpf_testmod_test_raw_tp_null_tp`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_get_current_task_btf`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf_misc.h`.
- BPF helpers/kfunc-style calls: `bpf_get_current_task_btf`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`tp_btf/bpf_testmod_test_raw_tp_null_tp`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
