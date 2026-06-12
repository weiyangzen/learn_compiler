# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/smfs.c

## Purpose
This file adapts mlx5 flow-steering objects to the software steering direct-rules API. It is a thin wrapper layer that creates/destroys matchers, actions, and rules using `mlx5dr` primitives while accepting mlx5 flow specs.

## Important APIs/Data Structures
Public functions are `mlx5_smfs_matcher_create`, `mlx5_smfs_matcher_destroy`, `mlx5_smfs_table_get_from_fs_ft`, `mlx5_smfs_action_create_dest_table`, `mlx5_smfs_action_create_flow_counter`, `mlx5_smfs_action_destroy`, `mlx5_smfs_rule_create`, and `mlx5_smfs_rule_destroy`. The wrappers translate `struct mlx5_flow_spec` match criteria and match values into `struct mlx5dr_match_parameters`.

## Control Flow
Matcher creation points a `mlx5dr_match_parameters` mask buffer at `spec->match_criteria` and passes the criteria enable mask to `mlx5dr_matcher_create`. Rule creation points a value buffer at `spec->match_value` and calls `mlx5dr_rule_create` with the caller's action array and flow source. Destroy and action helpers directly delegate to `mlx5dr`.

## Dependencies
The file depends on mlx5 direct rule steering headers, `struct mlx5_flow_spec`, and the lower-level `mlx5dr` API. It also uses the shared direct-rule match size `DR_SZ_MATCH_PARAM`.

## Integration Points
Flow steering code can use this wrapper when software-managed flow steering needs to operate on normal mlx5 flow specs and flow tables. It bridges classic fs objects and the steering/sws implementation.

## Risks
The wrappers pass pointers into caller-owned `mlx5_flow_spec` buffers; callers must keep specs valid for the called create operations. Match size and layout must remain consistent between `mlx5_flow_spec` and `mlx5dr` expectations.

## Test/Build Signals
Build requires software steering headers. Tests should create a matcher and rule from a representative flow spec, verify action creation/destruction, and confirm destroy paths tolerate normal object lifetimes.
