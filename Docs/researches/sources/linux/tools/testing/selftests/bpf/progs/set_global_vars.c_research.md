# Research: sources/linux/tools/testing/selftests/bpf/progs/set_global_vars.c

## Purpose

`set_global_vars.c` is a global data relocation and write coverage file in the BPF selftests. It builds BPF bytecode for `socket` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `socket`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `test_set_globals`.
- Local types: `Enum`, `Enumu64`, `Enums64`, `Struct`, `Struct3`, `Union`.

## Control Flow

At runtime the loader attaches the program sections (`socket`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value.

## Dependencies

- Includes: `bpf_experimental.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`, `stdbool.h`.
- It also depends on experimental BPF kfunc support for typed kernel objects, collection nodes, or lock primitives.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`socket`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
