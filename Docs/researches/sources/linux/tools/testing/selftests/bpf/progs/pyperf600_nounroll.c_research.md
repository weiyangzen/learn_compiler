# Research: sources/linux/tools/testing/selftests/bpf/progs/pyperf600_nounroll.c

## Purpose

`pyperf600_nounroll.c` is a compile-time variant wrapper for `pyperf.h`; it selects stack-depth/looping/subprogram configuration before including the shared Python stack sampler.

## Important APIs and Data Structures

- Attachment sections: none declared in this file.
- Maps/data stores: none declared in this file.
- Callable/program entry points: none declared in this file.
- Local types: none declared in this file.

## Control Flow

Control flow is inherited from `pyperf.h`. This wrapper changes preprocessor constants such as stack depth, loop strategy, global function use, or subprogram use, so the verifier sees a distinct instruction-count and call-graph shape while the runtime event path remains the shared pyperf sampler.

## Dependencies

- Includes: `pyperf.h`.

## Integration Points

`pyperf600_nounroll.c` integrates with the pyperf selftest loader as one named object variant. Userspace seeds `pidmap`, reads `eventmap`/perf events, and compares verifier acceptance and sampled stack metadata across variants.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
