# Research: sources/linux/drivers/soc/vt8500/wmt-socinfo.c

## Purpose
Registers VIA/WonderMedia SoC identity by reading the system configuration chip ID register, mapping the high chip ID bits to a family name, formatting silicon revision, and publishing SoC bus attributes.

## Important APIs/Data Structures
Important data is `chip_id_table[]`, `sccid_to_name`, and `struct soc_device_attribute`. Main driver functions are `wmt_socinfo_probe` and `wmt_socinfo_remove`.

## Control Flow
Probe maps the first MMIO resource with `devm_of_iomap`, reads the SCCID register, allocates SoC attributes, derives `family` from bits 31:16, derives revision as letter/digit from lower fields, formats raw `soc_id`, registers a SoC device, logs the result, and stores the registered SoC device for remove-time unregister.

## Dependencies
Depends on platform OF probing for `via,vt8500-scc-id`, MMIO access, devm allocation, SoC bus registration, and platform drvdata.

## Integration Points
Provides `/sys/devices/soc*` metadata for VIA/WonderMedia machines and helps identify revision-specific quirks. The Kconfig option `WMT_SOCINFO` selects SoC bus support and the Makefile builds this object.

## Risks
Unknown chip IDs are accepted as family `Unknown`, which preserves boot but may hide missing table updates. Revision formatting subtracts one from raw nibbles/bytes and assumes expected encoding. The SoC device must be unregistered on remove to avoid stale sysfs state.

## Test/Build Signals
Build with `CONFIG_WMT_SOCINFO`. Runtime signals include a `VIA/WonderMedia ... rev ...` log, valid `family`, `revision`, and `soc_id` attributes, and clean unregister when the platform device is removed.
