# Research: sources/linux/tools/testing/selftests/net/netdevice.sh

## Purpose
`netdevice.sh` is a broad network-interface smoke test for Ethernet-like devices. It tries to bring interfaces up, set MAC addresses, exercise configurable ethtool features, query ethtool dumps/statistics, and bring interfaces back down.

## Important APIs/Data Structures
The script defines kselftest skip code `4`, `NETDEV_STARTED`, optional `veth_created`, and a temporary device list. Functions include `kci_net_start`, `kci_net_setup`, `kci_netdev_ethtool_test`, `kci_netdev_ethtool`, `kci_netdev_stop`, and `kci_test_netdev`.

## Control Flow
After root and `ip` checks, the script lists `eth*` and `enp*s*` devices. If none exist, it creates a veth pair and tests `veth0`. For each device, it conditionally starts the interface, changes MAC if it started it, skips IP assignment, enumerates ethtool features and toggles non-fixed ones off/on/back to original state, tries ethtool dump/stat commands, then stops the interface if it was started by the test.

## Dependencies
It requires root privileges, `ip`, optionally `ethtool`, and physical or virtual Ethernet-like interfaces. Veth support is used as fallback when no device matches the name filters.

## Integration Points
This is a standalone net selftest that operates in the current network namespace rather than an isolated namespace unless it creates a fallback veth pair.

## Risks
It mutates real interfaces when they are initially down, including MAC address and feature toggles. The name-based interface discovery is narrow and may miss valid devices. It treats unsupported ethtool commands as expected failures for known return codes.

## Test/Build Signals
The script prints `PASS`, `FAIL`, `SKIP`, or `XFAIL` lines per operation but exits `0` at the end unless setup fails. This makes it more diagnostic than strictly aggregating failures.
