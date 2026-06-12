# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/ct.c

## Purpose
Adapts Linux TC connection-tracking actions to mlx5e TC offload attributes.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_ct` with validation, parse, post-parse, multi-table, and missability hooks. It uses `mlx5_tc_ct_parse_action`, `mlx5_tc_ct_flow_offload`, `TCA_CT_ACT_COMMIT`, and `TCA_CT_ACT_CLEAR`.

## Control Flow
Validation rejects CT commit as the final action because commit needs subsequent processing. Parsing delegates action interpretation to TC CT code, resets eswitch split accounting when needed, and marks the flow with `MLX5_ATTR_FLAG_CT`. Post-parse offloads the CT flow if the flag was set. Clear actions are treated as single-table and not missable, while other CT actions are multi-table and missable.

## Dependencies
Includes `act.h`, `en/tc_priv.h`, and `en/tc_ct.h`. It depends on eswitch-flow detection and CT offload internals.

## Integration Points
Registered in both FDB and NIC action tables. Integrates with the CT flow steering backends described by `ct_fs*.c` and with higher-level TC flow parsing through post-parse.

## Risks
CT action ordering is subtle; accepting a final commit would produce incomplete hardware behavior. Split-count resets affect subsequent forwarding actions. Missability and multi-table decisions drive restore/miss paths.

## Test/Build Signals
Build requires TC CT symbols. Runtime signals include CT commit/clear offloads, correct rejection of final commit-only rules, and working CT miss/restore behavior with eswitch flows.
