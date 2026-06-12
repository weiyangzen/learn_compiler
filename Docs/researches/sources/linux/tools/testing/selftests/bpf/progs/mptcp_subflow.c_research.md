# Research: sources/linux/tools/testing/selftests/bpf/progs/mptcp_subflow.c

## Purpose

`mptcp_subflow.c` is a MPTCP socket/subflow selftest coverage file in the BPF selftests. It builds BPF bytecode for `sockops`, `cgroup/getsockopt` and uses `BPF_MAP_TYPE_HASH` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `sockops`, `cgroup/getsockopt`.
- Maps/data stores: `BPF_MAP_TYPE_HASH`.
- Callable/program entry points: `mptcp_subflow`, `_check_getsockopt_subflow_mark`, `_check_getsockopt_subflow_cc`, `_getsockopt_subflow`.
- Local types: none declared in this file.
- Observable globals: `cc`, `pid`.

## Control Flow

At runtime the loader attaches the program sections (`sockops`, `cgroup/getsockopt`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_skc_to_mptcp_sock`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_setsockopt`, `bpf_core_cast`, `bpf_get_current_pid_tgid`.

## Dependencies

- Includes: `bpf_tracing_net.h`, `mptcp_bpf.h`.
- BPF helpers/kfunc-style calls: `bpf_skc_to_mptcp_sock`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_setsockopt`, `bpf_core_cast`, `bpf_get_current_pid_tgid`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`sockops`, `cgroup/getsockopt`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Socket programs depend on exact protocol, address-family, cgroup, and return-code semantics; broadening filters can affect unrelated traffic in the test namespace.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
