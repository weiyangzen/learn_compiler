# Research: sources/linux/drivers/soc/ux500/ux500-soc-id.c

## Purpose
Identifies ST-Ericsson DBx500/Ux500 SoCs by reading ASIC ID registers, registers SoC bus attributes, exposes manufacturing process metadata, and seeds device-specific backup RAM UID values into the entropy pool.

## Important APIs/Data Structures
Main data structures are `struct dbx500_asic_id`, global `dbx500_id`, `struct soc_device_attribute`, and the custom `process` sysfs attribute group. Key functions include `ux500_setup_id`, `ux500_read_asicid`, `ux500_print_soc_info`, `db8500_read_soc_id`, `soc_info_populate`, and `ux500_soc_device_init`.

## Control Flow
At `subsys_initcall`, the driver looks for `ste,dbx500-backupram`; if found, it reads CPU MIDR to choose the ASIC ID physical address, maps and reads the ID, decodes process, part number, and revision, reads a five-word UID from backup RAM, adds it to randomness, formats machine/family/revision/soc-id strings, and registers a SoC device with a custom `process` attribute.

## Dependencies
Depends on ARM CPU ID registers, hard-coded physical ASIC ID addresses, OF backup RAM discovery, `ioremap`, SoC bus registration, random subsystem device entropy, and sysfs attribute groups.

## Integration Points
Publishes Ux500 identity to `/sys/devices/soc*` and logs the decoded DB part/revision at boot. Consumers can inspect `soc_id`, `machine`, `family`, `revision`, and custom `process`.

## Risks
Unknown or unreadable ASIC IDs call `BUG()`, making this an early fatal path on unsupported variants. The ID-address table is hard-coded against CPU MIDR values. Several strings are dynamically allocated for SoC attributes and are not explicitly freed after registration failure except the top-level attribute object.

## Test/Build Signals
Build with `CONFIG_UX500_SOC_ID`. Runtime signals include a `DBxxxx` boot log, a registered SoC device on systems with `ste,dbx500-backupram`, correct UID formatting, and a `process` sysfs value of `Standard` or a nanometer string.
