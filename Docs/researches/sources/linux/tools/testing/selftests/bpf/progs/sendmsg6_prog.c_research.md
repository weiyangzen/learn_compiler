# Research: sources/linux/tools/testing/selftests/bpf/progs/sendmsg6_prog.c

## Purpose

`sendmsg6_prog.c` is a cgroup sendmsg address-rewrite coverage file in the BPF selftests. It builds BPF bytecode for `cgroup/sendmsg6` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `cgroup/sendmsg6`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `sendmsg_v6_prog`, `sendmsg_v6_v4mapped_prog`, `sendmsg_v6_wildcard_prog`, `sendmsg_v6_preserve_dst_prog`, `sendmsg_v6_deny_prog`.
- Local types: none declared in this file.

## Control Flow

At runtime the loader attaches the program sections (`cgroup/sendmsg6`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_htonl`, `bpf_htons`.

## Dependencies

- Includes: `linux/stddef.h`, `linux/bpf.h`, `sys/socket.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`, `bpf_sockopt_helpers.h`.
- BPF helpers/kfunc-style calls: `bpf_htonl`, `bpf_htons`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`cgroup/sendmsg6`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Socket programs depend on exact protocol, address-family, cgroup, and return-code semantics; broadening filters can affect unrelated traffic in the test namespace.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
