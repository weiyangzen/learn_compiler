# Research: sources/linux/tools/testing/selftests/bpf/progs/nested_trust_common.h

## Purpose

`nested_trust_common.h` provides the minimal shared structs used by the nested trust success/failure programs to model a map value containing an inner pointer.

## Important APIs and Data Structures

- Attachment sections: none declared in this file.
- Maps/data stores: none declared in this file.
- Callable/program entry points: none declared in this file.
- Local types: none declared in this file.

## Control Flow

This file has no standalone runtime control path; it is consumed by including BPF programs. Its definitions shape the control flow of those programs by fixing shared record layouts, constants, or implementation includes at compile time.

## Dependencies

- Includes: `stdbool.h`.
- BPF helpers/kfunc-style calls: `bpf_cpumask_test_cpu`, `bpf_cpumask_first_zero`.

## Integration Points

The header is included by both nested-trust success and failure objects, keeping the map value layout identical while the programs exercise different verifier trust paths.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
