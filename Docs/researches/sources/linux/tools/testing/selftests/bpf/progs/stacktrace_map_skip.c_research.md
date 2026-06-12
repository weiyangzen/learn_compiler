# Research: sources/linux/tools/testing/selftests/bpf/progs/stacktrace_map_skip.c

## Purpose

`stacktrace_map_skip.c` is a stack trace helper/map coverage file in the BPF selftests. It builds BPF bytecode for `tracepoint/sched/sched_switch` and uses `BPF_MAP_TYPE_STACK_TRACE`, `BPF_MAP_TYPE_HASH`, `BPF_MAP_TYPE_ARRAY` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `tracepoint/sched/sched_switch`.
- Maps/data stores: `BPF_MAP_TYPE_STACK_TRACE`, `BPF_MAP_TYPE_HASH`, `BPF_MAP_TYPE_ARRAY`.
- Callable/program entry points: `oncpu`.
- Local types: none declared in this file.
- Observable globals: `pid`, `control`, `failed`.

## Control Flow

At runtime the loader attaches the program sections (`tracepoint/sched/sched_switch`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_get_current_pid_tgid`, `bpf_get_stackid`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_get_stack`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_helpers.h`.
- BPF helpers/kfunc-style calls: `bpf_get_current_pid_tgid`, `bpf_get_stackid`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_get_stack`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`tracepoint/sched/sched_switch`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
