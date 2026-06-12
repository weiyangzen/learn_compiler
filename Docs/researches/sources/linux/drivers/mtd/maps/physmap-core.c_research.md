# Research: sources/linux/drivers/mtd/maps/physmap-core.c

## Purpose
`physmap-core.c` is the generic physical-memory MTD map driver. It supports platform-data and device-tree described flash/ROM/RAM windows, optional multiple maps concatenated into one MTD, VPP callbacks, address GPIO extension, and platform-specific OF helper hooks.

## Important APIs/Data Structures
`struct physmap_flash_info` tracks maps, per-map MTDs, concatenated MTD, VPP state, probe and partition parser lists, static partitions, address GPIOs, and window order. Key functions include `physmap_flash_probe()`, `physmap_flash_remove()`, `physmap_flash_of_init()`, `physmap_flash_pdata_init()`, and optional GPIO map operations.

## Control Flow
Probe counts memory resources, allocates map/MTD arrays, gets optional address GPIOs, enables runtime PM, initializes from OF or platform data, maps each resource, initializes map callbacks, probes the requested or fallback chip drivers, concatenates multiple devices if needed, then parses/registers partitions. Remove unregisters the combined MTD, destroys per-map MTDs, calls platform exit, and disables runtime PM. Optional compat code registers a legacy platform device from Kconfig constants.

## Dependencies
The file depends on platform devices, OF properties, MTD map/chip/concat/partition APIs, GPIO descriptors, runtime PM, and optional helper files for Gemini, IXP4xx, and Versatile.

## Integration Points
It is the core integration point for `physmap-flash` platform/OF devices and for chip probes such as CFI, JEDEC, QINFO, ROM, and RAM.

## Risks
Bad firmware data can choose the wrong bank width, probe type, endian swap, or map size. GPIO-assisted addressing supports only one map. Multiple MTD concatenation adds unwind complexity.

## Test/Build Signals
Build is controlled by `CONFIG_MTD_PHYSMAP` and helper configs. Runtime diagnostics include missing resources, bank-width errors, map-probe failures, fallback-to-ROM warnings, and partition registration errors.
