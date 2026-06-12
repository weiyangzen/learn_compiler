# Research: sources/linux/tools/testing/selftests/drivers/net/hw/tso.py

## Purpose
This selftest validates large segmentation offload behavior for plain TCP and tunnel encapsulations. It disables and enables relevant offload features, sends large TCP streams, and uses queue statistics to confirm that hardware GSO/LSO packet counters behave as expected.

## Important APIs and Data Structures
`query_nic_features()` caches hardware-supported, wanted, and partial-GSO features from `EthtoolFamily.features_get()`. `run_one_stream()` uses a TCP socket and remote `socat` server, then compares `tx-hw-gso-packets` and `tx-hw-gso-wire-packets` qstats before and after a 4 MiB send. `build_tunnel()` creates matching local and remote VXLAN/GRE/IP6GRE tunnel devices.

## Control Flow
`main()` creates `NetDrvEpEnv`, initializes feature and qstat capability state, builds a matrix of plain IPv4/IPv6 TCP, VXLAN, VXLAN checksum, GRE, and IP6GRE cases, and runs generated kselftest functions. Each generated case restores wanted features on exit, optionally creates a tunnel, verifies offload-disabled counters stay low, enables full or partial offload as appropriate, and verifies counters rise above expected thresholds.

## Dependencies
The test depends on remote endpoint connectivity, `socat`, ethtool feature toggles, netdev qstats for hardware GSO super-packet or wire-packet counters, and kernel support for the tested tunnel device types.

## Integration Points
It combines the driver feature API, qstats accounting, TCP socket behavior, tunnel netdevices, and remote listener setup. It is intended to catch regressions where advertised segmentation offload does not translate into actual hardware offload.

## Risks
Counter thresholds are best-effort and account for debug-kernel receiver limits, TCP overhead, and retransmissions. The test mutates many offload features and tunnel devices, making cleanup important. Devices without GSO qstats are skipped even if offload itself works.

## Test and Build Signals
Pass criteria are low GSO counters with features disabled, high enough counters with features enabled, low retransmission count, and successful tunnel setup/teardown where applicable. Skips cover missing IP version, missing feature, missing qstats, and unsupported tunnels.
