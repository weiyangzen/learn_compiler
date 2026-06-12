# Research: sources/linux/tools/testing/selftests/bpf/progs/rcu_tasks_trace_gp.c

## Purpose

`rcu_tasks_trace_gp.c` is a RCU tasks trace grace-period kfunc coverage file in the BPF selftests. It builds BPF bytecode for `syscall` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `syscall`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `call_rcu_tasks_trace`.
- Local types: none declared in this file.
- Observable globals: `done`.

## Control Flow

At runtime the loader attaches the program sections (`syscall`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_kfunc_call_test_call_rcu_tasks_trace`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `../test_kmods/bpf_testmod_kfunc.h`.
- BPF helpers/kfunc-style calls: `bpf_kfunc_call_test_call_rcu_tasks_trace`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`syscall`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
