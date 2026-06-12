# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/tc_flower_scale.sh

## Purpose
This shared scale module creates many offloaded IPv6 tc flower rules and validates rule offload counts and selected traffic hits.

## Important APIs/Data Structures
`TC_FLOWER_NUM_NETIFS=2` declares topology needs. Functions include setup/cleanup helpers, `tc_flower_addr`, `tc_flower_rules_create`, `tc_flower_test`, and `tc_flower_traffic_test`. A temporary batch file stores generated tc commands.

## Control Flow
Setup creates two simple interfaces with clsact. The test validates offload capability, generates `count` IPv6 destination-drop rules with `skip_sw`, runs `tc -b`, and counts `.options.in_hw` entries in tc JSON. Traffic validation sends packets to selected rule addresses and checks per-rule packet counters.

## Dependencies
It depends on the harness that sources it for `NETIFS`, `vrf_prepare`, `tc_offload_check`, `check_err_fail`, `$MZ`, and cleanup. Runtime tools include tc and jq.

## Integration Points
Spectrum and Spectrum-2 resource scale harnesses source this module and provide target counts via wrapper files.

## Risks
The code writes a temporary batch file and relies on cleanup to remove it. The offload-count expression subtracts one from the counted entries, so tc JSON shape changes could break validation.

## Test/Build Signals
Signals are batch insertion success or expected failure, offload count matching target, and selected tc packet counters incrementing after generated traffic.
