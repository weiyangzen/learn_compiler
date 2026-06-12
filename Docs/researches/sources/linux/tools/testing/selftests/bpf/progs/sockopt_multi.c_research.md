# Research: sources/linux/tools/testing/selftests/bpf/progs/sockopt_multi.c

## Purpose

`sockopt_multi.c` is a cgroup socket option manipulation coverage file in the BPF selftests. It builds BPF bytecode for `cgroup/getsockopt`, `cgroup/setsockopt` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `cgroup/getsockopt`, `cgroup/setsockopt`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `_getsockopt_child`, `_getsockopt_parent`, `_setsockopt`.
- Local types: none declared in this file.
- Observable globals: `page_size`.

## Control Flow

At runtime the loader attaches the program sections (`cgroup/getsockopt`, `cgroup/setsockopt`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value.

## Dependencies

- Includes: `netinet/in.h`, `linux/bpf.h`, `bpf/bpf_helpers.h`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`cgroup/getsockopt`, `cgroup/setsockopt`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Socket programs depend on exact protocol, address-family, cgroup, and return-code semantics; broadening filters can affect unrelated traffic in the test namespace.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
