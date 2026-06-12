# Research: sources/linux/tools/testing/selftests/net/reuseaddr_ports_exhausted.sh

## Purpose

This shell wrapper creates the namespace conditions needed for `reuseaddr_ports_exhausted`. It forces ephemeral port exhaustion by setting the local port range to a single port and enables autobind reuse.

## Important APIs/Data Structures

- `NETNS` is a randomly named temporary namespace.
- `setup()` creates the namespace, brings up loopback, sets `net.ipv4.ip_local_port_range` to `32768 32768`, and enables `net.ipv4.ip_autobind_reuse`.
- `cleanup()` deletes the namespace.
- `do_test()` runs `./reuseaddr_ports_exhausted` in the namespace.

## Control Flow

With `set -e`, the script installs an exit trap, calls `setup`, runs the compiled test binary with `ip netns exec`, and prints `tests done` if the binary succeeds.

## Dependencies

It depends on `ip netns`, sysctl write access, root privileges, and the compiled `reuseaddr_ports_exhausted` binary in the current directory.

## Integration Points

The wrapper supplies required kernel state for the C test. It isolates fixed loopback binding and sysctl changes from the host namespace.

## Risks

If `setup()` partially fails before the trap is installed or namespace deletion fails, state can be left behind. The script assumes the current working directory contains the binary.

## Test/Build Signals

Success prints `tests done` and exits zero. Any setup or binary failure aborts due to `set -e`; cleanup runs via trap.
