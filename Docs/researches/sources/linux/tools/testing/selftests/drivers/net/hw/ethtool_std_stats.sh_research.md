# Research: sources/linux/tools/testing/selftests/drivers/net/hw/ethtool_std_stats.sh

## Purpose
checks standardized ethtool statistic groups such as Ethernet control, MAC, and pause counters after controlled traffic generation.

## Important APIs/Data Structures
- Functions/classes: `traffic_test`, `test_eth_ctrl_stats`, `test_eth_mac_stats`, `test_pause_stats`, `setup_prepare`.
- Declared test cases: `test_eth_ctrl_stats`, `test_eth_mac_stats`, `test_pause_stats`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs traffic_test, test_eth_ctrl_stats, test_eth_mac_stats, test_pause_stats, setup_prepare, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/forwarding/lib.sh`
- `source "$lib_dir"/../../../kselftest/ktap_helpers.sh`
- `ip`
- `ethtool`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail. Additional local risks: cleanup traps must stay correct to avoid leaked namespaces/devices; JSON output parsing is sensitive to iproute2/kernel field changes.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness. Its `ALL_TESTS` list is the primary runtime dispatch surface.
