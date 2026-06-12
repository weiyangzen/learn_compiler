# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/connect_force_port.c

## Purpose
Verifies cgroup connect/getpeername/getsockname hooks can rewrite or report forced local and peer ports for IPv4 and IPv6 TCP/UDP sockets.

## Important APIs/data structures
Uses raw libbpf object APIs instead of a skeleton: `bpf_object__open_file`, `.bss` initial value, `bpf_object__find_program_by_name`, `bpf_prog_attach`, `getsockname`, and `getpeername`. Expected ports are `22222` or `22223` locally and `60000` remotely.

## Control flow
The test joins `/connect_force_port`, starts four server variants, and calls `run_test`. That function opens the proper BPF object, writes the current server port into `.bss`, attaches connect and name hooks to the cgroup, connects to the server, and verifies visible socket ports.

## Dependencies
Requires object files `connect_force_port4.bpf.o` and `connect_force_port6.bpf.o`, cgroup hooks, and loopback networking.

## Integration points
Connects cgroup socket address rewrite hooks with ordinary socket name APIs.

## Risks
The `type` argument is currently unused in `run_test`, so stream/datagram distinction depends on server helper behavior.

## Test/build signals
Success is exact local and peer port matches for all four family/type combinations.
