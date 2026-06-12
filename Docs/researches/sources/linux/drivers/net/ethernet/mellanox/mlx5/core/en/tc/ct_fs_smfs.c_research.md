# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/ct_fs_smfs.c

## Purpose
Implements the software steering (SMFS/DR) backend for TC connection-tracking flow rules.

## Important APIs and Data Structures
Defines SMFS matcher containers for NAT and non-NAT tables, each with six matcher slots for IPv4/IPv6 and TCP/UDP/GRE. `struct mlx5_ct_fs_smfs_rule` stores a DR rule, counter action, and matcher reference. Exports `mlx5_ct_fs_smfs_ops_get`.

## Control Flow
Init obtains DR tables from CT, CT NAT, and post-CT flow tables, creates a destination-table action, initializes matcher lists, and stores the NAT table. Rule add validates CT flow shape, creates a flow counter action, chooses protocol matcher, lazily creates/refcounts a matcher with a mask built from IP/protocol/ports/zone fields, then creates a DR rule with count, modify-header, and forward actions. Update creates a new DR rule with updated modify-header action, destroys the old rule, and swaps it in. Delete tears down rule, matcher ref, counter action, and wrapper.

## Dependencies
Includes refcounting, TC CT/private headers, common CT FS interface, and `lib/smfs.h`. Depends on DR matcher/rule/action APIs, CT validation, flow counter IDs, and mlx5 match-field macros.

## Integration Points
Selected by TC CT when software steering is active. Provides the same ops interface as DMFS/HMFS while using DR primitives.

## Risks
Matcher priority allocation is dynamic and protected by a lock; list corruption or refcount mistakes can break rule ordering. Update replaces rules rather than modifying in place, so failure must preserve the old rule. Mask generation must match CT tuple fields and hardware capabilities.

## Test/Build Signals
Build requires `CONFIG_MLX5_SW_STEERING`. Runtime signals include SMFS backend debug selection, CT tuple rule offload, rule updates, matcher cleanup, and valid counter action destruction.
