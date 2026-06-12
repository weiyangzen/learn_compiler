# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_io.c

## Purpose

This file provides the low-level register access helpers for the Ocelot switch core. It maps abstract `enum ocelot_reg` and target/register IDs to regmap offsets, initializes regmap fields, and creates MMIO regmaps for hardware resources.

## Important APIs/Data Structures

- `__ocelot_bulk_read_ix()`, `__ocelot_read_ix()`, `__ocelot_write_ix()`, and `__ocelot_rmw_ix()` access global target registers with an optional index/offset.
- `ocelot_port_readl()`, `ocelot_port_writel()`, and `ocelot_port_rmwl()` access per-port target regmaps.
- `__ocelot_target_read_ix()` and `__ocelot_target_write_ix()` address an explicit `enum ocelot_target`.
- `ocelot_regfields_init()` allocates `regmap_field` objects from chip-specific register-field descriptions.
- `ocelot_regmap_init()` ioremaps a platform resource and wraps it in a 32-bit regmap.

## Control Flow

All abstract register helpers call or rely on `ocelot_reg_to_target_addr()` or `ocelot->map[target][reg]` to resolve a logical register into a target regmap and byte offset. Read/write/rmw operations then call regmap APIs directly. Regfield initialization iterates from 0 to `REGFIELD_MAX`, skips empty descriptors, copies bit ranges and indexing metadata, and stores devm-managed regmap fields in `ocelot->regfields`.

## Dependencies

The file depends on `ocelot.h`, platform resources, Linux MMIO mapping, and regmap. It assumes `ocelot->targets[]` and `ocelot->map[][]` have already been populated by the chip driver.

## Integration Points

Almost every other Ocelot module uses these helpers through wrapper macros from `ocelot.h`, including devlink watermarks, FDMA/QS setup, PTP, MM, stats, VCAP, VLAN, and netdev operations. Platform probe code uses `ocelot_regmap_init()` for each register resource.

## Risks

The helpers use `WARN_ON(!target)` but continue into regmap access, so invalid target mapping can still lead to bad behavior after a warning. `ocelot_regmap_config.name` is a static config mutated per resource before `devm_regmap_init_mmio()`, which is common but worth noting for concurrent probe assumptions. `ocelot_port_rmwl()` performs a read-modify-write manually rather than using regmap update bits.

## Test/Build Signals

Build signals are broad because these helpers are linked into most Ocelot modules. Runtime signals include successful platform resource mapping, absence of target warnings, correct `regmap` debugfs names, and stable register read/write behavior across switch initialization.
