# Research: sources/linux/include/linux/mtd/spear_smi.h

## Purpose
Defines platform data for the SPEAr SMI flash interface and its attached flash chips.

## Important APIs/data structures
`MAX_NUM_FLASH_CHIP` limits chip count. `DEFINE_PARTS()` helps initialize one partition. `struct spear_smi_flash_info` stores memory type, bus width, fast-mode flag, partition count/table, and chip size. `struct spear_smi_plat_data` stores board name, clock rate, number of flash chips, and per-chip info.

Local declaration scan: 3 macros, 5 struct declarations, 0 enum declarations. Notable declarations include structs `spear_smi_flash_info`, `mtd_partition`, `spear_smi_plat_data`, `spear_smi_flash_info`, `device_node`.

## Control flow
Platform data describes each SMI-attached flash; the SMI driver configures bus width/fast mode/clock, maps chip resources, and registers MTD partitions from the supplied tables.

## Dependencies
Includes `linux/types.h`, `linux/mtd/partitions.h`, and `linux/platform_device.h`. Direct include scan: `<linux/types.h>`, `<linux/mtd/mtd.h>`, `<linux/mtd/partitions.h>`, `<linux/platform_device.h>`, `<linux/of.h>`.

## Integration points
Connects ST SPEAr platform descriptions to SMI flash controller support and MTD partitioning.

## Risks
Bus width, fast-mode, and clock-rate mismatches can cause probe or data errors. Partition helper defaults can hide missing offsets/sizes if reused incorrectly.

## Test/build signals
Build signals are SPEAr SMI platform builds. Runtime signals include chip detection across configured chips, clock setup, and expected partitions.
