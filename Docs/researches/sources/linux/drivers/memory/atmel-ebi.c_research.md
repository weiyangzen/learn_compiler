# Research: sources/linux/drivers/memory/atmel-ebi.c

## Purpose
This file implements the Atmel/Microchip External Bus Interface driver. It parses device-tree child timing/configuration properties, applies Static Memory Controller settings per chip select, manages EBI chip-select assignment, populates child devices, and restores configurations after resume.

## Important APIs/Data Structures
Important structures are `struct atmel_ebi`, which owns clocks, regmaps, SMC layout, caps, and configured device list; `struct atmel_ebi_dev`, which records one child device and its configured chip selects; `struct atmel_ebi_dev_config`, which pairs a chip select with `struct atmel_smc_cs_conf`; `struct atmel_ebi_caps`, which provides SoC-specific available chip selects, EBICSA offset, regmap name, and get/apply callbacks; and `struct atmel_smc_timing_xlate`, which maps DT timing property names to SMC converter functions.

## Control Flow
Probe allocates `struct atmel_ebi`, gets the EBI clock, resolves the `atmel,smc` syscon, gets the HSMC register layout and optional SMC clock, maps the SoC matrix/SFR regmap when EBICSA exists, reads address and size cell counts, and iterates available child nodes with `reg`. Each child is processed by `atmel_ebi_dev_setup()`, which validates chip-select numbers, allocates per-CS config storage, translates `atmel,smc-*` properties into SMC mode/timing fields, optionally applies the resulting SMC config to each CS, snapshots final config, clears the EBICSA bit to attach the CS to generic SMC logic when needed, and records the child for resume. Failed child setup disables that child by updating its `status` property. Finally, probe populates child platform devices. Resume reapplies all saved CS configurations.

## Dependencies
The driver depends on clocks, syscon/regmap, Atmel matrix and SMC/HSMC helpers, OF platform population, device property matching, and AT91 SFR constants. It is selected by `CONFIG_ATMEL_EBI` and expects compatible data from `atmel_ebi_id_table`.

## Integration Points
The driver integrates EBI bus setup with child devices such as NAND, SRAM, external Ethernet, ATA, or other memory-mapped peripherals described below the EBI node. SoC-specific capability tables connect compatible strings to SMC accessor variants and EBICSA register locations.

## Risks
Timing translation requires consistent DT properties: partial timing/config sets are rejected to avoid applying incomplete SMC settings. Clock period calculation uses `NSEC_PER_SEC / clk_rate`, so invalid or unexpected clock rates can affect timing conversion. Child setup failure mutates device-tree status at runtime to prevent population, which is intentional but can surprise debugging. Probe enables the SMC clock but has no explicit disable path in this file, relying on device-managed lifetime and built-in probe style.

## Test/Build Signals
Build coverage follows `CONFIG_ATMEL_EBI` with OF, MFD syscon, and Atmel SMC helpers. Runtime tests should validate each compatible capability table, legal and illegal chip-select masks, complete and incomplete `atmel,smc-*` property groups, EBICSA bit updates, child population, child disable on invalid config, and resume reapplication of saved SMC settings.
