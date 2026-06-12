# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_act.c

## Purpose
Implements post-action tables for TC offload flows that need to resume original actions after an intermediate operation such as sampling, metering, or multi-table processing.

## Important APIs and Data Structures
Defines `struct mlx5e_post_act` with namespace, chains, global flow table, priv pointer, and xarray of IDs. Defines `struct mlx5e_post_act_handle` with namespace, flow attr, rule, and allocated ID. Exports init/destroy, add/del, offload/unoffload, table getter, and handle-register set helper.

## Control Flow
Init verifies ignore-flow-level support, creates a global chains table, and initializes ID allocation. Add rewrites the post attribute to target the post-action table, clears decap/no-in-port-sensitive state, and allocates an ID. Offload creates a rule matching that ID in `FTEID_TO_REG` and executing the saved action attribute. Set-handle emits a modify-header action that writes the ID into the metadata register.

## Dependencies
Includes TC private headers, `en_tc.h`, `post_act.h`, `mlx5_core.h`, and `fs_core.h`. Depends on chains global table APIs, xarray, match-to-register helpers, and mlx5e rule offload/unoffload.

## Integration Points
Used by sample, police/post-meter, CT, and other multi-table actions that need a stable continuation target. The post-action flow table can be used as a sampler default table or branch target.

## Risks
Allocated IDs are limited by register bit width. Attribute mutation in add must preserve only actions valid in post-action context. Missing unoffload before delete can leave hardware rules behind.

## Test/Build Signals
Build validates chains and register mapping helpers. Runtime signals include post-action init success, rules matching `FTEID_TO_REG`, sample/police continuation working, and ID cleanup on flow deletion.
