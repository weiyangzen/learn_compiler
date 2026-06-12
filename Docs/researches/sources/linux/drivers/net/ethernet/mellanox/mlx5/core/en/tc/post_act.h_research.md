# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_act.h

## Purpose
Declares the post-action table API for mlx5e TC offload.

## Important APIs and Data Structures
Forward-declares `struct mlx5e_post_act`, `struct mlx5_flow_attr`, `struct mlx5e_priv`, and modify-header action storage. Declares initialization, destruction, handle add/delete, offload/unoffload, flow-table getter, and handle-setting helper.

## Control Flow
Callers create a post-action manager, allocate handles for continuation attributes, add a metadata-setting modify-header action to the pre-rule, offload the post rule, then unoffload/delete the handle during cleanup.

## Dependencies
Includes `en.h` and `lib/fs_chains.h`, exposing mlx5 namespace and chain types.

## Integration Points
Included by meter, sample, police, and TC setup code needing continuation tables.

## Risks
Callers must pair add/delete and offload/unoffload correctly. The API mutates supplied flow attributes for post-action context.

## Test/Build Signals
Compile-time signal is matching prototypes with `post_act.c`. Runtime signal is successful continuation after sample or meter actions.
