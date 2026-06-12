# Research: sources/linux/tools/testing/selftests/bpf/progs/socket_cookie_prog.c

## Purpose

`socket_cookie_prog.c` is a socket cookie propagation coverage file in the BPF selftests. It builds BPF bytecode for `cgroup/connect6`, `sockops`, `fexit/inet_stream_connect` and uses `BPF_MAP_TYPE_SK_STORAGE` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `cgroup/connect6`, `sockops`, `fexit/inet_stream_connect`.
- Maps/data stores: `BPF_MAP_TYPE_SK_STORAGE`.
- Callable/program entry points: `set_cookie`, `update_cookie_sockops`, `BPF_PROG`, `update_cookie_tracing`.
- Local types: `socket_cookie`.

## Control Flow

At runtime the loader attaches the program sections (`cgroup/connect6`, `sockops`, `fexit/inet_stream_connect`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_get_socket_cookie`, `bpf_sk_storage_get`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`, `bpf/bpf_tracing.h`.
- BPF helpers/kfunc-style calls: `bpf_get_socket_cookie`, `bpf_sk_storage_get`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`cgroup/connect6`, `sockops`, `fexit/inet_stream_connect`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Socket programs depend on exact protocol, address-family, cgroup, and return-code semantics; broadening filters can affect unrelated traffic in the test namespace.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
