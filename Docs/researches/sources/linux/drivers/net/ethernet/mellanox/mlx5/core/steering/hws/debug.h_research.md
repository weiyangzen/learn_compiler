# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/debug.h

## Purpose
`debug.h` declares the HWS debug dump format version, resource type IDs, pointer-to-ID helper, ICM address conversion helper, and debugfs init/uninit entry points.

## Important APIs and Data Structures
- `HWS_DEBUG_FORMAT_VERSION` identifies the CSV-like dump schema.
- `HWS_PTR_TO_ID()` masks a pointer to a 32-bit stable-looking debug identifier.
- `enum mlx5hws_debug_res_type` assigns numeric resource categories for contexts, context attributes/caps/queues/STCs, tables, matchers, matcher templates/definers/action templates, and action STE tables.
- `mlx5hws_debug_icm_to_idx()` converts a firmware ICM address to an index by shifting and masking.
- `mlx5hws_debug_init_dump()` and `mlx5hws_debug_uninit_dump()` manage debugfs dump exposure.

## Control Flow
Implementation code creates a debugfs file during context open and removes the debugfs tree during context close. Readers get a formatted dump keyed by the resource type IDs defined here.

## Dependencies
The header depends on context declaration, Linux integer types, debugfs dentry types through the context header, and HWS resource structures used by the implementation.

## Integration Points
`debug.c` uses these IDs to emit resource rows. Context lifecycle calls the init/uninit functions. Debug output includes data from command flow-table queries, context caps, send queues, STC pools, matchers, templates, definers, and action STE pools.

## Risks
- Consumers may parse numeric resource type IDs, so changing values is a compatibility break.
- `HWS_PTR_TO_ID()` truncates pointer identity and can collide in large dumps.
- ICM conversion assumes the address-to-index relationship encoded by current hardware layout.

## Test/Build Signals
Signals include debugfs file creation under the device tree, successful read of the context dump, stable resource type ordering/format, and clean debugfs removal on context close.
