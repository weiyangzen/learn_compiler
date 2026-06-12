# Research: sources/linux/tools/testing/selftests/net/ip_local_port_range.sh

## Purpose
This wrapper provides the namespace sysctl environment required by the `ip_local_port_range` binary.

## Important APIs and Data Structures
It has no functions of its own. It invokes `./in_netns.sh` with a shell command that enables `net.mptcp.enabled`, sets `net.ipv4.ip_local_port_range` to `40000 49999`, and runs `./ip_local_port_range`.

## Control Flow
Execution is a single delegated command inside a fresh network namespace. Any sysctl or test failure propagates through `in_netns.sh`.

## Dependencies
It depends on `/bin/sh`, `in_netns.sh`, sysctl support for MPTCP and IPv4 ephemeral port range, and the compiled test binary.

## Integration Points
The script is the intended entry point for `ip_local_port_range.c`; it ensures the hardcoded range expectations in the C tests match the namespace state.

## Risks
If MPTCP sysctl support is absent, the wrapper fails instead of skipping. The test binary should not be run without this wrapper unless an equivalent sysctl range is set.

## Test/Build Signals
There is no build step. Success is the underlying kselftest binary exiting zero; failures are surfaced directly from sysctl setup or harness assertions.
