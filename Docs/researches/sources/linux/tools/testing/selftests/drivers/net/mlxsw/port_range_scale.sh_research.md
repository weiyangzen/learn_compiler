# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/port_range_scale.sh

## Purpose
Reusable helper for scale testing mlxsw offload of many flower rules with unique UDP destination port ranges.

## Important APIs and Data Structures
Exports `PORT_RANGE_NUM_NETIFS=2`, topology helpers, `port_range_rules_create`, `__port_range_test`, `port_range_test`, setup, and cleanup. It generates a temporary tc batch file with `count` rules.

## Control Flow
Callers prepare two interfaces, then invoke `port_range_test count should_fail`. The helper verifies tc offload availability, batches rule insertion, and counts JSON tc filters with `.options.in_hw == true` to compare against the requested count.

## Dependencies
Depends on generic selftest helpers supplied by including harnesses, plus `tc -b`, `tc -j`, `jq`, and `tc_offload_check`.

## Integration Points
Provides scale coverage for mlxsw ACL port range resources, usually driven by spectrum-specific resource tests.

## Risks
Temporary batch files must be removed; offload count assumes no unrelated ingress filters. Large counts can hit resource limits, so caller `should_fail` must reflect expected capacity.

## Test/Build Signals
Signals are batch insertion result and hardware offload count. This file is a library, not standalone.
