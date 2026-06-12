# Research: sources/linux/tools/testing/selftests/bpf/progs/sock_destroy_prog_fail.c

## Purpose

`sock_destroy_prog_fail.c` is a socket iterator and destruction helper coverage file in the BPF selftests. It builds BPF bytecode for `tp_btf/tcp_destroy_sock` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `tp_btf/tcp_destroy_sock`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `BPF_PROG`, `trace_tcp_destroy_sock`.
- Local types: none declared in this file.

## Control Flow

At runtime the loader attaches the program sections (`tp_btf/tcp_destroy_sock`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_sock_destroy`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`.
- BPF helpers/kfunc-style calls: `bpf_sock_destroy`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`tp_btf/tcp_destroy_sock`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Several paths are intentionally negative verifier cases; making them load successfully, or changing the expected diagnostic, can hide verifier regressions.
- Socket programs depend on exact protocol, address-family, cgroup, and return-code semantics; broadening filters can affect unrelated traffic in the test namespace.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Verifier signal: expected-failure programs should fail with the annotated message or expected rejection path, while success companions continue to load.
