# Research: sources/linux/tools/testing/selftests/drivers/net/hw/hw_stats_l3_gre.sh

## Purpose
extends hardware L3 statistics coverage to GRE/IP-in-IP tunnel traffic for transmit and receive directions.

## Important APIs/Data Structures
- Functions/classes: `setup_prepare`, `cleanup`, `ping_ipv4`, `send_packets_ipv4`, `test_stats`, `test_stats_tx`, `test_stats_rx`.
- Declared test cases: `ping_ipv4`, `test_stats_rx`, `test_stats_tx`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs setup_prepare, cleanup, ping_ipv4, send_packets_ipv4, test_stats, test_stats_tx, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/forwarding/lib.sh`
- `source "$lib_dir"/../../../net/forwarding/ipip_lib.sh`
- `source "$lib_dir"/../../../net/forwarding/tc_common.sh`
- `ip`
- `ping`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail. Additional local risks: cleanup traps must stay correct to avoid leaked namespaces/devices.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness. Its `ALL_TESTS` list is the primary runtime dispatch surface.
