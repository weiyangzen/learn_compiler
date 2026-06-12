# Research: sources/linux/tools/testing/selftests/bpf/progs/stacktrace_ips.c

## Purpose

`stacktrace_ips.c` is a stack trace helper/map coverage file in the BPF selftests. It builds BPF bytecode for `kprobe`, `kprobe.multi`, `raw_tp/bpf_testmod_test_read`, `fentry/bpf_testmod_stacktrace_test`, `fexit/bpf_testmod_stacktrace_test` and uses `BPF_MAP_TYPE_STACK_TRACE` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `kprobe`, `kprobe.multi`, `raw_tp/bpf_testmod_test_read`, `fentry/bpf_testmod_stacktrace_test`, `fexit/bpf_testmod_stacktrace_test`.
- Maps/data stores: `BPF_MAP_TYPE_STACK_TRACE`.
- Callable/program entry points: `unused`, `kprobe_test`, `kprobe_multi_test`, `rawtp_test`, `fentry_test`, `fexit_test`.
- Local types: none declared in this file.
- Observable globals: `stack_key`.

## Control Flow

At runtime the loader attaches the program sections (`kprobe`, `kprobe.multi`, `raw_tp/bpf_testmod_test_read`, `fentry/bpf_testmod_stacktrace_test`, `fexit/bpf_testmod_stacktrace_test`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_get_stackid`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`.
- BPF helpers/kfunc-style calls: `bpf_get_stackid`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`kprobe`, `kprobe.multi`, `raw_tp/bpf_testmod_test_read`, `fentry/bpf_testmod_stacktrace_test`, `fexit/bpf_testmod_stacktrace_test`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
