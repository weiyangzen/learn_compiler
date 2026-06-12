# Research: sources/linux/tools/testing/selftests/bpf/progs/strobemeta.c

## Purpose

`strobemeta.c` builds the strobemeta BPF program by defining the BPF target macro and including the shared `strobemeta.h` implementation.

## Important APIs and Data Structures

- Attachment sections: none declared in this file.
- Maps/data stores: none declared in this file.
- Callable/program entry points: none declared in this file.
- Local types: none declared in this file.

## Control Flow

This file has no standalone runtime control path; it is consumed by including BPF programs. Its definitions shape the control flow of those programs by fixing shared record layouts, constants, or implementation includes at compile time.

## Dependencies

- Includes: `strobemeta.h`.

## Integration Points

The file integrates the shared strobemeta implementation into the BPF selftest build by selecting the BPF compilation path before inclusion.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
