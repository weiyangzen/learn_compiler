# Research: sources/linux/tools/testing/selftests/bpf/progs/profiler.h

## Purpose

`profiler.h` defines the shared event schema, payload-size constants, configuration record, and function-stat identifiers used by the profiler BPF selftest programs.

## Important APIs and Data Structures

- Attachment sections: none declared in this file.
- Maps/data stores: none declared in this file.
- Callable/program entry points: none declared in this file.
- Local types: `data_type`, `filemod_type`, `ancestors_data_t`, `var_metadata_t`, `cgroup_data_t`, `var_sysctl_data_t`, `var_kill_data_t`, `var_exec_data_t`, `var_fork_data_t`, `var_filemod_data_t`, plus 4 more.

## Control Flow

This file has no standalone runtime control path; it is consumed by including BPF programs. Its definitions shape the control flow of those programs by fixing shared record layouts, constants, or implementation includes at compile time.

## Dependencies

- Includes: none declared in this file.

## Integration Points

`profiler.h` integrates with profiler selftests that configure maps, attach syscall/scheduler/VFS probes, and validate emitted event payloads and BPF function statistics.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
