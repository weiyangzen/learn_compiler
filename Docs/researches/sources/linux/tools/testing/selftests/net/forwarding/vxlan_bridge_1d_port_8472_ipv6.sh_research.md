# Research: sources/linux/tools/testing/selftests/net/forwarding/vxlan_bridge_1d_port_8472_ipv6.sh

## Purpose
Runs the IPv6-underlay 802.1d VXLAN bridge base test with nonstandard UDP port 8472 and only ping coverage. It validates that the basic IPv4 and IPv6 overlay paths work with the alternate VXLAN port.

## Important APIs/data structures
The wrapper sets `VXPORT=8472`, sets `ALL_TESTS` to `ping_ipv4` and `ping_ipv6`, and sources `vxlan_bridge_1d_ipv6.sh`. All functions and devices are inherited from that base script.

## Control flow
After variable assignment, sourcing the base script triggers its setup, waits, `test_all`, and cleanup trap. The narrowed `ALL_TESTS` limits execution to ping path checks.

## Dependencies
Dependencies are inherited from the IPv6 base: `lib.sh`, `tc_common.sh`, `ip`, `bridge`, `tc`, `ping`, `ping6`, and forwarding harness helpers. Correct relative sourcing is required.

## Integration points
It connects alternate VXLAN UDP port coverage to the IPv6-underlay bridge test and ensures `tc flower dst_port $VXPORT` checks follow the override.

## Risks
The wrapper skips flood, unicast, ECN, TOS, TTL, and reapply tests, so it provides only basic connectivity coverage. It is also sensitive to base-script side effects at source time.

## Test/build signals
Expected signals are successful `ping_ipv4` and `ping_ipv6` logs and a final successful `$EXIT_STATUS`, with the base script reporting UDP port 8472.
