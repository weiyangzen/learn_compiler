# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/smfs.h

## Purpose
This header declares the mlx5 software-managed flow steering wrapper API around direct-rule steering objects.

## Important APIs/Data Structures
It includes `steering/sws/mlx5dr.h` and `dr_types.h`, exposing `struct mlx5dr_table`, matcher, action, and rule types. It declares helpers to create/destroy matchers, obtain a direct-rule table from a flow-steering table, create destination-table and counter actions, destroy actions, and create/destroy rules.

## Control Flow
Callers obtain an `mlx5dr_table` from an mlx5 flow table, create a matcher from a flow spec, create actions, create rules, and later destroy rules, actions, and matchers.

## Dependencies
The header depends on the software steering direct-rule headers and mlx5 flow-spec definitions supplied by users. It is not guarded by a local configuration stub.

## Integration Points
`smfs.c` implements the declarations. Flow steering modules include this header when they need direct-rule objects without embedding `mlx5dr` calls everywhere.

## Risks
Because direct-rule types are exposed, users remain coupled to the `mlx5dr` ABI. Destroy order is caller-owned and must mirror object dependencies.

## Test/Build Signals
Build validates steering/sws headers are present. Runtime tests should cover the normal matcher/action/rule lifecycle through this API.
