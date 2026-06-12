# Research: sources/linux/tools/testing/selftests/bpf/progs/mptcpify.c

## Purpose

`mptcpify.c` is a MPTCP socket/subflow selftest coverage file in the BPF selftests. It builds BPF bytecode for `fmod_ret/update_socket_protocol` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `fmod_ret/update_socket_protocol`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `BPF_PROG`, `mptcpify`.
- Local types: none declared in this file.
- Observable globals: `pid`.

## Control Flow

At runtime the loader attaches the program sections (`fmod_ret/update_socket_protocol`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_get_current_pid_tgid`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf_tracing_net.h`.
- BPF helpers/kfunc-style calls: `bpf_get_current_pid_tgid`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`fmod_ret/update_socket_protocol`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Socket programs depend on exact protocol, address-family, cgroup, and return-code semantics; broadening filters can affect unrelated traffic in the test namespace.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
