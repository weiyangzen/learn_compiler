# Research: sources/linux/tools/testing/selftests/bpf/progs/profiler3.c

## Purpose

`profiler3.c` is a compile-time variant wrapper for the profiler selftest; it sets configuration macros and includes `profiler.inc.h` so the same implementation is built under a different verifier shape.

## Important APIs and Data Structures

- Attachment sections: none declared in this file.
- Maps/data stores: none declared in this file.
- Callable/program entry points: none declared in this file.
- Local types: none declared in this file.

## Control Flow

Control flow is inherited from `profiler.inc.h`. This wrapper changes compile-time knobs such as unrolling or inlining so the same profiler event handlers are validated under a different generated BPF program shape.

## Dependencies

- Includes: `profiler.inc.h`.

## Integration Points

`profiler3.c` integrates with profiler selftests that configure maps, attach syscall/scheduler/VFS probes, and validate emitted event payloads and BPF function statistics.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
