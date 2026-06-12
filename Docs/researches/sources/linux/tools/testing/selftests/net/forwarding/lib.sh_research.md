# Research: sources/linux/tools/testing/selftests/net/forwarding/lib.sh

## Purpose
Implements the central shell library for forwarding selftests: interface discovery, tool defaults, skip/version checks, VRF/VLAN/bridge/tunnel/team helpers, traffic generation, packet capture, result accounting, multicast helpers, payload construction, and cleanup utilities.

## Important APIs/Data Structures
- functions: `driver_name_get`, `netif_find_driver`, `check_tc_version`, `check_tc_erspan_support`, `check_tc_mpls_support`, `check_tc_mpls_lse_stats`, `check_tc_shblock_support`, `check_tc_chain_support`, `check_tc_action_hw_stats_support`, `check_tc_fp_support`, `check_ethtool_lanes_support`, `check_ethtool_mm_support`, `check_ethtool_counter_group_support`, `check_ethtool_pmac_std_stats_support`, `check_locked_port_support`, `check_port_mab_support`, `check_driver`, `check_mtools_version`
- major helper families include `check_*`, `vrf_*`, `simple_if_*`, `vlan_*`, `bridge_*`, `tunnel_*`, `team_*`, `tc_*`, `ping*_test`, `learning_test`, `flood_*`, `start_traffic`, `tcpdump_*`, `mcast_packet_test`, `mc_*`, `payload_template_*`, and result helpers such as `log_test`

## Control Flow
Consumers source the file, optionally override environment defaults, define `ALL_TESTS` and topology setup, then call helpers for device setup and traffic assertions. `tests_run` executes named test functions while `RET` and `EXIT_STATUS` aggregate kselftest results. Helper families configure netdevices, poll state, read `tc`/bridge counters, run ping/mausezahn/tcpdump traffic, manage multicast daemons, and restore state during cleanup.

## Dependencies
- sources `"$net_forwarding_dir/../lib.sh"`
- uses command/helper families `ip`, `tc`, `bridge`, `vlan_`, `vrf_`, `simple_if_`, `tunnel_`, `team_`, `ping_`, `$MZ`, `mausezahn`, `tcpdump`
- sets defaults for `PING`, `PING6`, `ARPING`, `MZ`, `TEAMD`, `MCD`, `MC_CLI`, `TC_FLAG`, timing constants, and NETIF creation/discovery; sources the parent selftest `lib.sh`

## Integration Points
Every shell file in this group either sources this file directly or through a topical library. It defines the execution contract used by `ALL_TESTS`, `setup_wait`, `pre_cleanup`, and kselftest status handling.

## Risks
Because this library is global and stateful, risks include variable-name collisions, tests depending on implicit globals, hardware/software offload differences, version-dependent JSON parsing, and cleanup order bugs affecting unrelated tests.

## Test/Build Signals
Signals are indirect: importers pass when helper setup succeeds, version checks skip appropriately, counters/pings match expectations, and `tests_run` reports stable kselftest statuses.
