# Research: sources/linux/drivers/soc/mediatek/mtk-socinfo.c

## Purpose
This file implements the MediaTek SoC information driver. It reads eFuse-backed NVMEM cells, matches them against a table of known SoC identities, and registers a Linux `soc_device` with family and SoC ID information.

## Important APIs/Data Structures
`struct mtk_socinfo` stores device state and the registered `soc_device`. `struct socinfo_data` stores SoC name, segment name, marketing name, and up to two cell values. `socinfo_data_table` maps known IDs to products such as Kompanio and Genio families. `MTK_SOCINFO_ENTRY()` is the table initializer macro.

## Control Flow
Probe allocates state, calls `mtk_socinfo_get_socinfo_data()`, then registers the socinfo node. Cell reading locates the parent NVMEM device, finds child nodes named `socinfo-data1` and `socinfo-data2`, reads their offsets, and compares collected values against the table. Remove unregisters the `soc_device`.

## Dependencies
The driver depends on NVMEM, OF platform registration, sys_soc, and the parent NVMEM device exposing the expected child cell names. Kconfig requires `NVMEM_MTK_EFUSE` and selects `SOC_BUS`.

## Integration Points
The driver exposes detected SoC information through the kernel SoC bus to userspace. It is a platform driver named `mtk-socinfo`, normally created as a child of the NVMEM/eFuse provider.

## Risks
Unknown cell values cause probe failure after a warning, so new SoC segments require table updates. The driver reads at most two cells and stops when a cell is absent. `segment_name` is stored but not currently exported in the `soc_device_attribute`.

## Test/Build Signals
Build with `CONFIG_MTK_SOCINFO` and `NVMEM_MTK_EFUSE`. Runtime signals include successful NVMEM cell reads, a matched table entry, a log line naming the detected MediaTek family and SoC ID, and a registered SoC bus device.
