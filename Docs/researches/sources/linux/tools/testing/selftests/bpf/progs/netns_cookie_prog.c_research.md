# Research: sources/linux/tools/testing/selftests/bpf/progs/netns_cookie_prog.c

## Purpose

`netns_cookie_prog.c` is a network namespace cookie helper coverage file in the BPF selftests. It builds BPF bytecode for `sockops`, `sk_msg`, `tcx/ingress`, `cgroup_skb/ingress` and uses `BPF_MAP_TYPE_SK_STORAGE`, `BPF_MAP_TYPE_SOCKMAP` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `sockops`, `sk_msg`, `tcx/ingress`, `cgroup_skb/ingress`.
- Maps/data stores: `BPF_MAP_TYPE_SK_STORAGE`, `BPF_MAP_TYPE_SOCKMAP`.
- Callable/program entry points: `get_netns_cookie_sockops`, `get_netns_cookie_sk_msg`, `get_netns_cookie_tcx`, `get_netns_cookie_cgroup_skb`.
- Local types: none declared in this file.

## Control Flow

At runtime the loader attaches the program sections (`sockops`, `sk_msg`, `tcx/ingress`, `cgroup_skb/ingress`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_sk_storage_get`, `bpf_get_netns_cookie`, `bpf_sock_map_update`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_helpers.h`.
- BPF helpers/kfunc-style calls: `bpf_sk_storage_get`, `bpf_get_netns_cookie`, `bpf_sock_map_update`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`sockops`, `sk_msg`, `tcx/ingress`, `cgroup_skb/ingress`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
