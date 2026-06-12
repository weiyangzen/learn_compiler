# Research: sources/linux/tools/testing/selftests/net/io_uring_zerocopy_tx.sh

## Purpose
This wrapper builds a two-namespace veth topology and runs transmit/receive tests for `io_uring_zerocopy_tx` against `msg_zerocopy`. With no arguments it runs a matrix of IPv4, IPv6, UDP, TCP, and zerocopy modes.

## Important APIs and Data Structures
Constants define namespace names, veth name, jumbo MTU, fixed MAC addresses, IPv4/IPv6 endpoint addresses, the transmitter binary, the receiver binary, and `net.core.optmem_max`. `do_test()` starts the receiver in the destination namespace, waits briefly, starts the transmitter in the source namespace, and waits for the receiver.

## Control Flow
No-argument mode recursively invokes the script for IP versions `4` and `6`, modes `1..3`, UDP batches, and TCP single-request runs. Argument mode parses IP version and transmit mode, maps some transmit modes to raw receive mode, installs cleanup, creates namespaces and veths, assigns addresses, raises optmem, enables `kernel.io_uring_disabled=0` if needed, runs one test, and restores the sysctl on cleanup.

## Dependencies
It depends on bash, iproute2, sysctl, namespace privileges, `io_uring_zerocopy_tx`, `msg_zerocopy`, and kernel io_uring support.

## Integration Points
The script is the selftest entry point for the C transmitter. It also reuses `msg_zerocopy` as the receiver for TCP, UDP, raw, and packet-style receive paths.

## Risks
The cleanup path unconditionally deletes both namespaces, so early setup failures may print cleanup errors under `set -e`. Temporarily changing `kernel.io_uring_disabled` is host-global. The receiver is backgrounded; if transmitter setup fails, the final `wait` and trap are responsible for surfacing state cleanly.

## Test/Build Signals
Successful no-argument execution ends with `OK. All tests passed`; individual runs print `ipv<version> <mode> ...` and `ok`. Failures are nonzero exits from namespace setup, sysctl writes, receiver, or transmitter.
