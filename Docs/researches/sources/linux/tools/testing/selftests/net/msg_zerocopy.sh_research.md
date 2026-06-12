# Research: sources/linux/tools/testing/selftests/net/msg_zerocopy.sh

## Purpose
`msg_zerocopy.sh` is the automated harness for `msg_zerocopy`, creating a controlled two-namespace topology and running zerocopy and non-zerocopy transfer checks. With no arguments it runs IPv4/IPv6 TCP and UDP smoke coverage.

## Important APIs/Data Structures
The script defines namespace names with a random suffix, veth/dummy devices, IPv4/IPv6 prefixes, MTU `65535`, and `net.core.optmem_max` tuning. Its `do_test()` function runs a receiver in one namespace and a sender in the other, passing `-Z 0` or `-Z 1` to assert copied versus true zerocopy completion behavior.

## Control Flow
No-argument mode recursively invokes itself for `4 tcp`, `6 tcp`, `4 udp`, and `6 udp`. Argument mode parses IP family and transmit mode, derives receive mode for packet/raw-header cases, installs cleanup, creates namespaces/devices/routes, enables forwarding in the second namespace, then runs `do_test()` twice: once with normal sends and once with `-z` zerocopy.

## Dependencies
It requires root privileges implicitly through `ip netns`, the local `./msg_zerocopy` binary, `ip`, `sysctl`, veth and dummy device support, IPv4/IPv6 networking, and optional support for requested raw/packet modes.

## Integration Points
The script supplies the network setup for `msg_zerocopy.c` and selects receiver modes that avoid packet-socket clone behavior. It is normally launched by kselftest as a network selftest program.

## Risks
Cleanup assumes both namespaces exist; early failures before creation may produce cleanup noise. The tx-only UDP/raw path relies on dummy routing and forwarding to exercise non-copied zerocopy completions. Large MTU and optmem settings may behave differently under constrained environments.

## Test/Build Signals
A full no-argument pass prints `OK. All tests passed`; individual argument-mode passes print `OK`. Any failed sender invocation or receiver wait changes `ret` and returns nonzero.
