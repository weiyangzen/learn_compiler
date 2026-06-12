# Research: sources/linux/tools/testing/selftests/drivers/net/hw/rss_input_xfrm.py

## Purpose
This selftest validates symmetric RSS input transforms. With a symmetric transform enabled, packets whose UDP source and destination ports are swapped should hash to the same receive CPU.

## Important APIs and Data Structures
`EthtoolFamily.rss_get()` and `rss_set()` manage the `input-xfrm` set. The script searches ethtool constants for transform names containing `sym`, such as symmetric xor/or-xor modes. `socket.SO_INCOMING_CPU` reads the receive CPU for each test packet.

## Control Flow
For each IPv4 and IPv6 wrapper, `test_rss_input_xfrm()` requires at least two CPUs, remote `socat`, and Python support for `SO_INCOMING_CPU`. It enables an available symmetric transform if not already configured and defers restoration. It then tries up to 100 random UDP port pairs, requiring 10 successful pairs where traffic with swapped ports lands on the same CPU, while the set of observed CPUs includes at least two CPUs overall.

## Dependencies
The test requires the relevant IP version, remote `socat`, RSS input-transform support in ethtool netlink, multiple CPUs, and a hardware/IRQ setup where RSS can distribute traffic to more than one CPU.

## Integration Points
It directly exercises the ethtool RSS `input-xfrm` netlink attribute and validates the driver hash pipeline against live traffic. It complements `rss_api.py`, which focuses on API semantics.

## Risks
The test catches all exceptions inside the retry loop, so repeated transient failures end in a generic traffic failure. CPU-based validation depends on IRQ affinity and queue mapping. Devices that support symmetric transforms but do not spread the chosen traffic over multiple CPUs may fail the final diversity check.

## Test and Build Signals
Success requires matching CPUs for swapped-port pairs and at least two CPUs observed across successful trials. Skips occur for missing symmetric transform support, insufficient CPUs, missing `SO_INCOMING_CPU`, missing `socat`, or missing IP connectivity.
