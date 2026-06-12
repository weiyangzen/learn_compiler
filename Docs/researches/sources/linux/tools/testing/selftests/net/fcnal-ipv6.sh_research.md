# Research: sources/linux/tools/testing/selftests/net/fcnal-ipv6.sh

## Purpose
This wrapper runs the shared functional networking harness with only the IPv6 test group selected.

## Important APIs and Data Structures
The file contains `./fcnal-test.sh -t ipv6`. In `fcnal-test.sh`, the `ipv6` group expands to IPv6 ping, TCP, UDP, bind, runtime, and netfilter coverage.

## Control Flow
Execution is delegated entirely to `fcnal-test.sh`; this wrapper does not define functions, variables, setup, or cleanup. The child script's status becomes the wrapper status.

## Dependencies
It depends on `/bin/sh`, a runnable sibling `fcnal-test.sh`, and the transitive IPv6 test dependencies of that harness, including namespaces, veth, VRF, `ip`, `ping`, `nettest`, and netfilter tools.

## Integration Points
This is a narrow kselftest entry point for IPv6-only functional testing, useful when a test runner wants smaller shards than the full functional suite.

## Risks
Relative invocation requires the expected working directory. There is no local validation that IPv6 is enabled; any skip or failure handling is delegated to the harness.

## Test and Build Signals
There is no compile signal. Runtime success, failure, or skip is exactly the result of `fcnal-test.sh -t ipv6`.
