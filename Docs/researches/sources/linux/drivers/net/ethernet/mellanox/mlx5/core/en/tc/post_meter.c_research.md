# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_meter.c

## Purpose
Builds post-meter steering tables that branch packets after rate or MTU metering into conform/green and exceed/red paths with correct counters.

## Important APIs and Data Structures
Defines rate table state with one flow table, group, green/red rules, and attrs; MTU state with separate green and red tables; and `struct mlx5e_post_meter_priv` selecting rate or MTU mode. Exports flow table getters, `mlx5e_post_meter_init`, and cleanup.

## Control Flow
Rate mode creates one unmanaged flow table, a flow group matching packet color register C5, and red/green rules that attach drop or action counters. MTU mode creates separate true/false tables and default rules. Init dispatches by post-meter type, and cleanup destroys rules, groups, tables, and private state in reverse order.

## Dependencies
Includes `en/tc_priv.h`, `post_meter.h`, and `en/tc/post_act.h`. Depends on mlx5 flow table/group APIs, eswitch offloaded rule APIs, packet-color register mapping, flow counters, and branch flow attributes.

## Integration Points
Used by police action parsing with `meter.c` to implement conform/exceed behavior. Branch attributes typically point into post-action or final action paths.

## Risks
Rate and MTU modes have different table shapes; cleanup must match the selected type. Counter ownership is external, so add-rule clears count action ownership to avoid freeing borrowed counters. Incorrect packet-color matching can invert meter branches.

## Test/Build Signals
Build requires flow table and eswitch rule APIs. Runtime signals include police conform/exceed branching, correct action/drop counters, MTU meter branch tables, and cleanup without dangling flow rules.
