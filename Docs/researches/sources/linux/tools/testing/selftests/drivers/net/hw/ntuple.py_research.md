# Research: sources/linux/tools/testing/selftests/drivers/net/hw/ntuple.py

## Purpose
This selftest checks that ethtool NFC / ntuple flow steering rules direct TCP and UDP IPv4/IPv6 traffic to the intended RX queue without leaking traffic to unrelated queues.

## Important APIs and Data Structures
`NtupleField` enumerates source IP, destination IP, source port, and destination port match fields. `EthtoolFamily.channels_get()` discovers queue capacity, and `NetdevFamily.qstats_get()` reads per-RX-queue packet counters. `ksft_variants()` expands one queue-steering case into protocol, IP version, and field-combination variants.

## Control Flow
Each variant requires the requested IP version and active `ntuple-filters`. `_setup_isolated_queue()` ensures at least two queues, may increase queue count to four, then configures RSS so all default traffic lands on queue 0. The test installs an ntuple rule targeting a random nonzero queue, sends matching traffic with `socat`, reads queue counters before and after, and asserts that at least the sent packets reached the target queue while all other idle queues stayed unused.

## Dependencies
The test depends on a local and remote endpoint from `NetDrvEpEnv`, ethtool ntuple support, queue statistics through netdev netlink, `socat` on the remote host, and working IPv4/IPv6 connectivity depending on the variant.

## Integration Points
It exercises driver RX flow classifier programming through `ethtool -N`, RSS indirection changes through `ethtool -X`, channel changes through ethtool netlink, and queue counters through netdev netlink.

## Risks
Traffic steering assertions depend on queue statistics settling and on background traffic staying low. The test isolates default traffic to queue 0 to reduce noise but still assumes no other significant traffic uses the chosen target or idle queues during measurement.

## Test and Build Signals
Passing variants show at least 40 packets on the target queue and zero packets on idle queues. Skips occur when the driver lacks ntuple filters, queue capacity, `socat`, or the requested IP version. The script is interpreted directly and has no build artifact.
