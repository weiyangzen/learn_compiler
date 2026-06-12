# Research: sources/linux/tools/testing/selftests/bpf/progs/sock_destroy_prog.c

## Purpose

`sock_destroy_prog.c` is a socket iterator and destruction helper coverage file in the BPF selftests. It builds BPF bytecode for `cgroup/connect6`, `iter/tcp`, `iter/udp` and uses `BPF_MAP_TYPE_ARRAY` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `cgroup/connect6`, `iter/tcp`, `iter/udp`.
- Maps/data stores: `BPF_MAP_TYPE_ARRAY`.
- Callable/program entry points: `sock_connect`, `iter_tcp6_client`, `iter_tcp6_server`, `iter_udp6_client`, `iter_udp6_server`.
- Local types: none declared in this file.

## Control Flow

At runtime the loader attaches the program sections (`cgroup/connect6`, `iter/tcp`, `iter/udp`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_sock_destroy`, `bpf_get_socket_cookie`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_skc_to_tcp6_sock`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_endian.h`, `bpf_tracing_net.h`.
- BPF helpers/kfunc-style calls: `bpf_sock_destroy`, `bpf_get_socket_cookie`, `bpf_map_update_elem`, `bpf_map_lookup_elem`, `bpf_skc_to_tcp6_sock`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`cgroup/connect6`, `iter/tcp`, `iter/udp`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Socket programs depend on exact protocol, address-family, cgroup, and return-code semantics; broadening filters can affect unrelated traffic in the test namespace.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
