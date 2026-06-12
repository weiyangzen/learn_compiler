# Research: sources/linux/drivers/mtd/lpddr/qinfo_probe.c

## Purpose
`qinfo_probe.c` probes LPDDR flash devices through the PFOW overlay-window QINFO interface and hands discovered devices to the LPDDR command-set layer.

## Important APIs/Data Structures
The exported probe path is `lpddr_probe(struct map_info *map)`, registered through `struct mtd_chip_driver lpddr_chipdrv` with name `qinfo_probe`. `struct qinfo_query_info qinfo_array[]` maps named QINFO records to major/minor selectors. `struct lpddr_private` stores manufacturer/device IDs, QINFO fields, chip count, and chip shift.

## Control Flow
`lpddr_probe()` calls `lpddr_probe_chip()`. The chip probe checks `pfow_base` bounds, verifies the PFOW signature, queries QINFO fields such as device size, block size, buffer size, hardware partitions, suspend support, and operation timings, then allocates a flexible `lpddr_private` with virtual chips. If discovery succeeds, the probe stores `map->fldrv_priv` and calls `lpddr_cmdset()`. Returned MTD size is clipped to the map size.

## Dependencies
This file depends on MTD map/chip-driver registration, PFOW command registers, QINFO definitions, and `lpddr_cmdset()` from `lpddr_cmds.c`.

## Integration Points
`register_mtd_chip_driver()` makes the probe available to map drivers that call `do_map_probe("qinfo_probe", map)`, notably generic physmap when LPDDR is enabled.

## Risks
`lpddr_info_query()` polls a fixed 20 attempts and does not fail if the device never reports ready; it still reads command data. QINFO string lookup ends in `BUG()` for invalid internal IDs. Cleanup relies on freeing `qinfo` and private data only after `lpddr_cmdset()` failure.

## Test/Build Signals
Build requires `CONFIG_MTD_QINFO_PROBE`. Runtime logs include missing PFOW string, probe address beyond map size, and visibility reduction when chip size exceeds the mapped window.
