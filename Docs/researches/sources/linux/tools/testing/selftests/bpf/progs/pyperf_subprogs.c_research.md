# Research: sources/linux/tools/testing/selftests/bpf/progs/pyperf_subprogs.c

## Purpose

`pyperf_subprogs.c` is a Python stack sampling selftest variant file in the BPF selftests. It builds BPF bytecode for no attach section beyond maps/license and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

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

`pyperf_subprogs.c` integrates with the pyperf selftest loader as one named object variant. Userspace seeds `pidmap`, reads `eventmap`/perf events, and compares verifier acceptance and sampled stack metadata across variants.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
