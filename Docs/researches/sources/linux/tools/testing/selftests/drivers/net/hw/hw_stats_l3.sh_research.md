# Research: sources/linux/tools/testing/selftests/drivers/net/hw/hw_stats_l3.sh

## Purpose
tests hardware L3 statistics on routed IPv4 and IPv6 traffic, including enablement, reporting, reconfiguration, and cleanup cases.

## Important APIs/Data Structures
- Functions/classes: `h1_create`, `h1_destroy`, `h2_create`, `h2_destroy`, `router_rp1_200_create`, `router_rp1_200_destroy`, `router_create`, `router_destroy`, `setup_prepare`, `cleanup`, `ping_ipv4`, `ping_ipv6`.
- Declared test cases: `ping_ipv4`, `ping_ipv6`, `test_stats_rx_ipv4`, `test_stats_tx_ipv4`, `test_stats_rx_ipv6`, `test_stats_tx_ipv6`, `respin_enablement`, `reapply_config`, `test_stats_report_rx`, `test_stats_report_tx`, `test_destroy_enabled`, `test_double_enable`.

## Control Flow
Sets shell error handling and traps, loads shared net selftest helpers when needed, prepares namespaces/devices, runs h1_create, h1_destroy, h2_create, h2_destroy, router_rp1_200_create, router_rp1_200_destroy, records errors through the kselftest shell helpers, then performs cleanup.

## Dependencies
- `source "$lib_dir"/../../../net/forwarding/lib.sh`
- `source "$lib_dir"/../../../net/forwarding/tc_common.sh`
- `ip`
- `ping`
- `jq`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail. Additional local risks: cleanup traps must stay correct to avoid leaked namespaces/devices; JSON output parsing is sensitive to iproute2/kernel field changes.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness. Its `ALL_TESTS` list is the primary runtime dispatch surface.
