# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs_hmfs.c

## Purpose
Implements the hardware steering (HMFS/HWS) backend for TC connection-tracking flow rules.

## Important APIs and Data Structures
Defines `struct mlx5_ct_fs_hmfs` with HWS CT/NAT tables, post-CT forward action, last action, HWS context, matcher lock, and fixed matcher arrays for NAT and non-NAT traffic. Rule wrappers store a HWS BWC rule, matcher reference, and counter. Exports `mlx5_ct_fs_hmfs_ops_get`.

## Control Flow
Init maps flow tables to HWS tables, creates shared destination-table and last actions, and initializes matcher state. Rule add validates the flow, chooses NAT/non-NAT and IPv4/TCP/GRE matcher index, lazily creates/refcounts a BWC matcher, fills counter/modify-header/forward/last actions, and creates a HWS BWC rule. Delete destroys the rule, releases counter action and matcher. Update rebuilds rule actions and updates the existing HWS rule action list.

## Dependencies
Includes TC CT/private headers, `fs_core.h`, and HWS steering headers. Depends on HWS BWC matcher/rule APIs, modify-header HWS action data, flow counter HWS action helpers, and CT flow validation.

## Integration Points
Used by TC CT when hardware steering tables back the CT pipeline. Shares the `mlx5_ct_fs_ops` interface with DMFS and SMFS.

## Risks
Matcher indexing covers only IPv4/IPv6 times TCP/UDP/GRE assumptions; unsupported protocols can collapse into UDP-like handling. Counter HWS action references must be released on every failure path. Missing backing HWS tables disables the backend.

## Test/Build Signals
Build requires `CONFIG_MLX5_HW_STEERING` and HWS symbols. Runtime signals include backend init selecting HMFS, CT/NAT rule add/update/delete, matcher refcount cleanup, and no leaked HWS actions or counters.
