# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/diag/rsc_dump.c

## Purpose
Implements mlx5 firmware resource dumps for health diagnostics, including menu discovery, command creation, DMA-backed dump triggering, and cleanup.

## Important APIs/Data Structures
- `struct mlx5_rsc_dump` stores PD, mkey, menu item count, and firmware segment type mapping.
- `struct mlx5_rsc_dump_cmd` stores the firmware command buffer and target memory size.
- Public APIs include `mlx5_rsc_dump_create()`, `mlx5_rsc_dump_init()`, `mlx5_rsc_dump_cmd_create()`, and `mlx5_rsc_dump_next()`.

## Control Flow
Create checks `resource_dump` capability and allocates state. Init allocates PD/mkey and reads the firmware menu to map symbolic segment IDs to firmware segment types. A dump command maps a page for DMA, programs mkey/address, accesses `MLX5_REG_RESOURCE_DUMP`, validates sequence numbers, and returns whether more chunks remain. Cleanup destroys mkey and PD.

## Dependencies
Depends on mlx5 debug capabilities, register access, PD/mkey allocation, DMA page mapping, firmware resource dump layouts, and exported Linux mlx5 rsc dump keys.

## Integration Points
Ethernet health code uses this module to attach binary queue/resource dumps to devlink fmsg reports.

## Risks
Menu parsing is firmware-driven; unknown segment names are skipped, making later requests unsupported. Sequence mismatch returns `-EIO`. Callers must provide pages at least as large as requested `key->size` and loop while `mlx5_rsc_dump_next()` returns positive.

## Test/Build Signals
Build validates firmware layout macros. Runtime signals include successful menu read at init, binary devlink dumps for supported segments, and clean `-EOPNOTSUPP` on unsupported hardware.
