# Research: sources/linux/tools/testing/selftests/bpf/xdping.c

## Purpose
`xdping` is a small userspace driver for an XDP ping BPF program. It attaches the program to an interface, optionally runs in server mode, triggers ordinary `ping` traffic for client mode, reads RTT samples from a BPF map, and detaches on cleanup.

## Important APIs/data structures
- Uses global `ifindex` and `xdp_flags` with default `XDP_FLAGS_UPDATE_IF_NOEXIST`.
- `get_stats` reads a `struct pinginfo` record from a BPF map and prints per-sequence results.
- `cleanup` detaches XDP from the selected interface on signal/exit.
- Uses the generated skeleton or companion BPF object infrastructure available to BPF selftests, plus `struct pinginfo` from `xdping.h`.

## Control flow
`main` parses command-line options, resolves an interface, configures attach mode/count/peer address, loads `<argv0>_kern.bpf.o`, selects `xdping_server` or `xdping_client`, and attaches it. Server mode waits until interrupted. Client mode seeds the map with destination/count data, sleeps for setup, runs the system `ping` command, reads RTT samples from the map, deletes the map entry, and detaches.

## Dependencies
The file depends on libbpf, BPF map operations, XDP attach support on the target interface, network reachability to the remote address, and the shared `xdping.h` layout.

## Integration points
It integrates userspace setup and reporting with an XDP-resident ping implementation. It is part of BPF selftests/samples that validate XDP packet processing with map-based telemetry.

## Risks
- XDP attach can fail if an existing program is present or driver/generic mode flags are mismatched.
- Timing and packet-loss results depend on real network behavior, not just BPF correctness.
- Cleanup is signal-driven, so abrupt process termination can leave an XDP program attached.

## Test/build signals
Build signal is successful BPF selftests compilation with the XDP ping userspace and BPF components. Runtime signal is successful attach, printed sequence statistics up to the requested count, and successful detach during cleanup.
