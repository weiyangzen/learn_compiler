# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/tc_police_scale.sh

## Purpose
This shared scale module creates many tc flower rules with police actions and verifies they are offloaded.

## Important APIs/Data Structures
`TC_POLICE_NUM_NETIFS=2` declares topology requirements. Functions include `tc_police_rules_create`, `__tc_police_test`, `tc_police_test`, `tc_police_setup_prepare`, and `tc_police_cleanup`.

## Control Flow
Setup initializes a host and a switch port with clsact. The test checks offload support, generates a temporary tc batch file with IPv6 flower matches and police actions, applies it, then counts `options.in_hw == true` in tc JSON.

## Dependencies
It expects a sourcing harness to provide `NETIFS`, VRF helpers, `tc_offload_check`, and error helpers. Runtime dependencies are tc, jq, and mlxsw police offload.

## Integration Points
Spectrum and Spectrum-2 resource scale harnesses source this module and supply capacity targets via wrapper-specific `tc_police_get_target`.

## Risks
Temporary batch file cleanup is not explicit in this file, so harness cleanup must be robust. If tc JSON changes or police sharing is introduced, one-rule-one-offload assumptions may break.

## Test/Build Signals
Signals are batch insertion success or expected failure and exact offloaded police rule count matching requested target.
