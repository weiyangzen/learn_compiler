# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/meter.h

## Purpose
Declares mlx5e TC flow meter types and APIs for police/meter offload.

## Important APIs and Data Structures
Defines `enum mlx5e_flow_meter_mode`, `struct mlx5e_flow_meter_params`, `struct mlx5e_flow_meter_handle`, and `struct mlx5e_meter_attr`. Declares meter modify/get/put/update/replace, namespace getter, flow meter manager init/cleanup, stats query, and conditional base-ID helper.

## Control Flow
Callers initialize a flow meter manager, replace or get meter handles by police index, update parameters as needed, attach meter attributes to flow parsing, query stats, then put/free handles and cleanup the manager.

## Dependencies
Forward-declares post-meter, ASO object, flow meter manager, and flow attr types. Uses mlx5 flow counters and namespace types from surrounding includes.

## Integration Points
Included by police action parsing, post-meter setup, and TC teardown code. `struct mlx5e_meter_attr` links parsed police parameters to a live meter and post-meter branch state.

## Risks
The handle exposes refcount and counter pointers to implementation users; misuse can double-put or leak hardware counters. MTU meters do not use ASO object slots, so code must respect `params.mtu`.

## Test/Build Signals
Compile-time signal is consistency with `meter.c`. Runtime signal is police action offload, stats reporting, and correct behavior with `CONFIG_MLX5_CLS_ACT` disabled stubs.
