# Research: sources/linux/tools/testing/selftests/net/forwarding/mirror_lib.sh

## Purpose
Defines generic mirroring helper functions for installing `tc mirred egress mirror` actions and verifying mirrored IPv4, IPv6, ICMP, and VLAN traffic with packet counters.

## Important APIs/Data Structures
- functions: `mirror_install`, `mirror_uninstall`, `is_ipv6`, `mirror_test`, `do_test_span_dir_ips`, `quick_test_span_dir_ips`, `test_span_dir_ips`, `test_span_dir`, `do_test_span_vlan_dir_ips`, `quick_test_span_vlan_dir_ips`, `fail_test_span_vlan_dir_ips`, `quick_test_span_vlan_dir`, `fail_test_span_vlan_dir`

## Control Flow
Callers install a mirror action from a source device/direction to a destination device, install protocol-specific capture filters, send mausezahn ICMP/ICMPv6 traffic from H1 or H2 VRFs, compute counter deltas, and uninstall capture and mirror filters.

## Dependencies
- uses command/helper families `ip`, `tc`, `vlan_`, `vrf_`, `$MZ`

## Integration Points
Sourced by GRE and non-GRE mirror scenario scripts; it depends on global host variables, `tc_rule_stats_get`, `icmp_capture_*`, `vlan_capture_*`, and `check_err` from `lib.sh`.

## Risks
The helper assumes preference `1000` for mirror filters and uses `$swp1` in `mirror_uninstall`, so callers must align their device globals and avoid conflicting filter priorities.

## Test/Build Signals
Success is observed through `mirror_test`, `quick_test_*`, `full_test_*`, or VLAN capture counters matching expected packet counts, followed by zero `EXIT_STATUS`.
