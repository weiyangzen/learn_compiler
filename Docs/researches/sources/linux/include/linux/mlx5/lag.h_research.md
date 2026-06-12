# Research: sources/linux/include/linux/mlx5/lag.h

## Purpose
This header exposes the mlx5 LAG demultiplexing API. It lets callers initialize and clean up a LAG demux flow table, add or delete vport-indexed demux rules, and query a device sequence/index value for LAG-related routing.

## Important APIs/Data Structures
The header forward-declares `struct mlx5_core_dev`, `struct mlx5_flow_table`, and `struct mlx5_flow_table_attr`. The exported APIs are `mlx5_lag_demux_init()`, `mlx5_lag_demux_cleanup()`, `mlx5_lag_demux_rule_add()`, `mlx5_lag_demux_rule_del()`, and `mlx5_lag_get_dev_seq()`.

`mlx5_lag_demux_init()` takes a core device and flow table attributes, implying that the demux table is created through the flow-steering layer. Rule add/delete operations use a vport number and vport index to bind traffic selection to a specific representor or device slot.

## Control Flow
A caller initializes LAG demux state for a device with flow table attributes, adds demux rules for vports as they become active, deletes rules as vports are removed or remapped, and finally cleans up demux state. `mlx5_lag_get_dev_seq()` provides an ordering or selection value that consumers can use when coordinating multiple devices in a LAG setup.

## Dependencies
The header only includes `linux/types.h` and relies on forward declarations to avoid pulling in flow-steering or core-driver headers. Full use depends on `struct mlx5_core_dev` from `driver.h` and `struct mlx5_flow_table_attr` from `fs.h`.

## Integration Points
`fs.h` declares `mlx5_create_lag_demux_flow_table()`, which complements the initialization API here. `driver.h` stores a `struct mlx5_lag *` in `struct mlx5_priv` and declares broader LAG predicates and queries, while this header focuses on demux table/rule management. Eswitch representor flows can provide the vport numbers and indexes consumed by the demux rules.

## Risks
The minimal declaration surface means callers must include the correct concrete type definitions before using fields in `struct mlx5_flow_table_attr`. Rule add/delete symmetry is important; leaked demux rules can misroute traffic after vport changes. Vport number and vport index must refer to the same logical endpoint, especially in multi-port or representor-heavy configurations.

## Test/Build Signals
Build signals include successful compilation of LAG users with only this lightweight header plus the needed concrete mlx5 headers. Runtime signals include successful demux initialization, correct traffic distribution to added vports, clean rule deletion, cleanup without leaked flow tables, and stable device sequence values across expected LAG topology changes.
