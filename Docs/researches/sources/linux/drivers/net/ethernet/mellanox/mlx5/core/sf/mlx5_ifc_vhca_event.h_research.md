# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/mlx5_ifc_vhca_event.h

## Purpose
This header defines firmware interface layouts for querying and modifying VHCA state used by mlx5 SF management.

## Important APIs/Data Structures
`enum mlx5_ifc_vhca_state` defines `INVALID`, `ALLOCATED`, `ACTIVE`, `IN_USE`, and `TEARDOWN_REQUEST`. Bit-layout structs describe `vhca_state_context`, `query_vhca_state` input/output, field-select bits for modify, and `modify_vhca_state` input/output. Important fields include `arm_change_event`, `vhca_state`, `sw_function_id`, `embedded_cpu_function`, and `function_id`.

## Control Flow
The header has no executable flow. It supplies layout definitions consumed by mlx5 field macros in VHCA event and SF hardware-table code.

## Dependencies
It depends on mlx5 IFC bitfield conventions and inclusion by files that already provide MLX5 field access macros.

## Integration Points
`sf/vhca_event.c` uses these layouts to query state, arm events, and set software function IDs. `sf/devlink.c`, `sf/dev/dev.c`, and `sf/hw_table.c` interpret the state enum when updating SF state machines.

## Risks
Bit offsets must match firmware ABI exactly. Any layout mismatch affects command encoding/decoding and can mis-handle SF lifecycle state. The enum values are part of cross-file state-machine assumptions.

## Test/Build Signals
Build validates struct names referenced by `MLX5_ST_SZ_*` and `MLX5_GET/SET`. Runtime validation comes from successful VHCA query/modify commands and correct state transitions during SF activation/deactivation.
