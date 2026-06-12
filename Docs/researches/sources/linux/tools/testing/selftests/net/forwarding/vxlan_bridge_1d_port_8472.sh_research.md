# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_bridge_1d_port_8472.sh

## Purpose
Runs a narrow 802.1d VXLAN bridge smoke test on UDP destination port 8472 instead of the default 4789. The script is a wrapper, not an independent topology implementation.

## Important APIs/data structures
It sets `VXPORT=8472`, overrides `ALL_TESTS` to only `ping_ipv4`, and sources `vxlan_bridge_1d.sh`. All topology functions, bridge/VXLAN devices, namespace setup, and cleanup are inherited from the sourced base script.

## Control flow
Shell evaluation first exports the wrapper variables, then `source vxlan_bridge_1d.sh` executes the base script body. Because the base script performs setup and runs `test_all` at load time, this wrapper immediately executes the reduced test set.

## Dependencies
Dependencies are the same as `vxlan_bridge_1d.sh`: `lib.sh`, `ip`, `bridge`, `tc`, and the forwarding selftest harness. The wrapper also depends on being run from a directory where `vxlan_bridge_1d.sh` is sourceable by relative path.

## Integration points
It verifies that nonstandard VXLAN port 8472 is honored throughout device creation and `tc` matching in the base script.

## Risks
Only IPv4 ping coverage is retained, so flood, unicast, ECN, TTL, TOS, and learning regressions on port 8472 would not be caught here. Relative sourcing can fail if invoked from an unexpected working directory outside the kselftest runner.

## Test/build signals
The useful signal is a successful `ping_ipv4` run from the base script with log output showing `Running tests with UDP port 8472`.
