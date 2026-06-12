# Research: sources/linux/tools/testing/selftests/net/so_incoming_cpu.c

## Purpose
`so_incoming_cpu.c` validates `SO_INCOMING_CPU` steering for TCP `SO_REUSEPORT` listeners. It checks that connections processed on a given CPU are delivered to the listener configured for that CPU.

## Important APIs and Data Structures
The kselftest fixture `so_incoming_cpu` stores the server fd array and bind address. Fixture variants set `SO_INCOMING_CPU` before `SO_REUSEPORT`, before `listen`, after `listen`, or after all listeners are listening. Helpers include `setup_netns`, `set_so_incoming_cpu`, `create_server`, `create_servers`, `create_clients`, and `verify_incoming_cpu`.

## Control Flow
Each test unshares a new network namespace, brings up loopback, narrows the local port range, disables `tcp_tw_reuse`, creates one nonblocking reuseport listener per CPU, and pins the client process to each CPU while opening multiple TCP connections. Verification accepts the expected number of connections from each listener and checks `getsockopt(SO_INCOMING_CPU)` on accepted sockets. Additional cases add an unspecified-CPU listener and confirm it does not steal traffic.

## Dependencies
It depends on kselftest harness, `unshare(CLONE_NEWNET)`, `sched_setaffinity`, loopback setup via `ip`, TCP, `SO_REUSEPORT`, `SO_INCOMING_CPU`, and a machine with at least two CPUs.

## Integration Points
The file is a kselftest harness binary with fixture variants and test cases. It mutates per-namespace sysctls to keep port allocation and TIME_WAIT reuse deterministic.

## Risks
CPU affinity and packet processing may behave differently under constrained containers, CPU hotplug, or cgroup CPU masks. The number of clients scales with online processors and available ports. System command `ip link set lo up` must be available even though most logic is in C.

## Test/Build Signals
Harness assertions produce structured kselftest pass/fail output. Success logs that `SO_INCOMING_CPU` is likely working with the accepted socket count. Assertion failures identify socket, sysctl, affinity, accept, or CPU mismatch problems.
