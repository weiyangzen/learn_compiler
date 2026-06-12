# Research: sources/linux/drivers/regulator/aat2870-regulator.c

## Purpose
`aat2870-regulator.c` provides regulator framework support for the AnalogicTech AAT2870 MFD's four LDO outputs. It directly uses parent MFD read/update callbacks rather than regmap.

## Important APIs/Data Structures
- `struct aat2870_regulator` stores the parent `aat2870_data`, descriptor, enable register metadata, and voltage-selector register metadata.
- Ops: `aat2870_ldo_ops` implements list/map voltage, selector set/get, enable/disable, and is-enabled checks.
- Voltage table: `aat2870_ldo_voltages[]` contains 16 ascending LDO voltages from 1.2 V to 3.3 V.
- Descriptor macro: `AAT2870_LDO()` creates descriptors for LDOA-LDOD.
- Probe entry: `aat2870_regulator_probe()`.

## Control Flow
Probe uses `pdev->id` to find the matching static descriptor through `aat2870_get_regulator()`. That helper also derives enable bit position and voltage register/shift/mask from the LDO ID. Probe then stores the parent MFD pointer, fills regulator config with platform init data, registers the regulator, and saves the regulator device as platform driver data.

## Dependencies
The driver depends on `MFD_AAT2870_CORE`, platform devices created by that MFD, regulator core, and parent-provided `read`/`update` callbacks.

## Integration Points
The platform driver name and module alias are `aat2870-regulator`; Kconfig `REGULATOR_AAT2870` controls the Makefile entry `aat2870-regulator.o`. Board/platform data supplies regulator constraints and consumers.

## Risks
The static `aat2870_regulators[]` entries are mutated by probe to add register metadata and parent pointer, so multiple devices would share state. Register address/shift derivation depends on ID contiguity from `AAT2870_ID_LDOA` through `LDOD`. The driver has no OF match support in this file.

## Test/Build Signals
Build requires `CONFIG_MFD_AAT2870_CORE` and regulator framework. Runtime signals include valid platform IDs for LDOA-LDOD, successful parent MFD callbacks, and working selector/enable operations through regulator consumers.
