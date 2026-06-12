# Research: sources/linux/tools/testing/selftests/net/in_netns.sh

## Purpose
This helper runs an arbitrary command inside a fresh network namespace with loopback enabled. Other selftests use it to isolate per-test sysctls, flowlabel state, and port allocation behavior from the host and from each other.

## Important APIs and Data Structures
The script defines one generated namespace name in `NETNS`, plus `setup()` and `cleanup()` helpers. It uses `ip netns add`, `ip -netns <ns> link set lo up`, `ip netns exec`, and `ip netns del`.

## Control Flow
With `set -e`, the script creates a unique namespace, installs an `EXIT` trap, brings `lo` up, executes the passed command inside that namespace, and exits with the command's status.

## Dependencies
It depends on `/bin/sh`, `mktemp`, iproute2's `ip netns` support, and privileges to create and delete network namespaces.

## Integration Points
It is invoked by wrapper tests such as `ipv6_flowlabel.sh` and `ip_local_port_range.sh` to provide a minimal isolated environment without duplicating namespace setup logic.

## Risks
Cleanup assumes namespace deletion succeeds. A failed `setup()` before the trap runs could leave partial state, and namespace names are generated with `mktemp -u`, so uniqueness is probabilistic rather than atomically reserved.

## Test/Build Signals
There is no compile step. Successful runs are signaled by the child command's own output and exit code; setup failures stop the script immediately because of `set -e`.
