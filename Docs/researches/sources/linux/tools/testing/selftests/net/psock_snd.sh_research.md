# Research: sources/linux/tools/testing/selftests/net/psock_snd.sh

## Purpose

`psock_snd.sh` runs a curated set of packet-socket send regression cases against the `psock_snd` binary. It covers raw/datagram sends, bound/unbound sends, qdisc bypass, VLAN, virtio-net headers, checksum offload, GSO, MTU boundaries, and truncated packets.

## Important APIs/Data Structures

- Constants derive IPv4/UDP header sizes, MTU, MSS, virtio-net header length, Ethernet header length, and maximum MTU/MSS boundaries.
- Test invocations use `./in_netns.sh ./psock_snd` so each case runs in an isolated namespace.
- Expected failures are expressed with shell negation, for example `(! ./in_netns.sh ./psock_snd -v -c -C)`.

## Control Flow

With `set -e`, the script runs functional checks first, then MTU and truncation bounds, then GSO bounds. A command that unexpectedly fails aborts the script; a command marked as expected failure must fail or the script aborts. It prints a label before each case and ends with `OK. All tests passed`.

## Dependencies

It depends on `in_netns.sh`, the compiled `psock_snd` binary, shell arithmetic, and namespace-capable packet socket execution. The underlying binary depends on AF_PACKET support.

## Integration Points

The script is the kselftest-facing scenario driver for `psock_snd.c`. It translates low-level options into named regression cases that are easier for kselftest logs to diagnose.

## Risks

The script assumes exact failure behavior for invalid checksum offset, oversize MTU payloads, and truncation cases. Kernel behavior changes can turn expected failures into successes, which should be reviewed carefully rather than blindly updating negation. The hardcoded MTU arithmetic must match packet construction in `psock_snd.c`.

## Test/Build Signals

Success is the final `OK. All tests passed` line and zero exit. Any unexpected command status stops the script because `set -e` is active.
