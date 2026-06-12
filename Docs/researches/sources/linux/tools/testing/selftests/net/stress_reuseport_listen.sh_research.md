# Research: sources/linux/tools/testing/selftests/net/stress_reuseport_listen.sh

## Purpose

`stress_reuseport_listen.sh` is the harness for the reuseport listen stress binary. It creates an isolated namespace, enables binding to non-local IPv6 addresses, raises the file descriptor limit, and runs the C helper with a high listener count.

## Important APIs and Data Structures

The shell functions are `setup` and `cleanup`. `setup` calls `setup_ns NS`, enables `net.ipv6.ip_nonlocal_bind=1` in that namespace, and sets `ulimit -n` to `NR_FILES=24100`. `cleanup` deletes the namespace and restores the saved descriptor limit `SAVED_NR_FILES`.

The test parameters are fixed in the final command: `./stress_reuseport_listen 300 80`, producing 300 VIPs with 80 reuseport sockets each, or 24,000 listening sockets.

## Control Flow

The script sources `lib.sh`, saves the current file limit, installs `cleanup` as an exit trap, runs setup, then executes the compiled helper inside the namespace with `ip netns exec`. Any failure in namespace setup, sysctl, ulimit, or the binary propagates through the shell exit status.

## Dependencies

It depends on `lib.sh`, `ip netns`, `sysctl`, enough privilege to create namespaces and change sysctls, and the compiled `stress_reuseport_listen` binary in the current working directory. It also assumes the host allows a per-process file descriptor limit high enough for 24,100 descriptors.

## Integration Points

The script integrates the C stress program into the kselftest net environment. It provides the namespace and sysctl conditions required by the program's non-local IPv6 VIP binding pattern.

## Risks

The fixed descriptor limit and socket count can fail on constrained systems even when kernel reuseport behavior is correct. The script does not explicitly check root privileges or command availability, relying on helper/tool failures. If the process is killed before the trap runs, the namespace or ulimit state may need manual inspection.

## Test and Build Signals

The script itself is not built. Runtime success is the C program's timing output and zero exit status; failure signals include namespace/sysctl errors, inability to raise `ulimit`, missing binary, or socket/listen errors from the helper.
