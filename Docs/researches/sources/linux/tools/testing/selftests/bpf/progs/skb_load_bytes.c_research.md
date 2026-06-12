# Research: sources/linux/tools/testing/selftests/bpf/progs/skb_load_bytes.c

## Purpose

`skb_load_bytes.c` is a skb helper/verifier boundary coverage file in the BPF selftests. It builds BPF bytecode for `tc` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `tc`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `skb_process`.
- Local types: none declared in this file.
- Observable globals: `load_offset`, `test_result`.

## Control Flow

At runtime the loader attaches the program sections (`tc`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_skb_load_bytes`.

## Dependencies

- Includes: `linux/bpf.h`, `bpf/bpf_helpers.h`.
- BPF helpers/kfunc-style calls: `bpf_skb_load_bytes`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`tc`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
