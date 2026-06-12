# Research: sources/linux/include/linux/regulator/of_regulator.h

## Purpose
This header declares OpenFirmware/Device Tree helper routines for regulator initialization data and regulator child-node matching.

## Important APIs/Data Structures
`struct of_regulator_match` stores a regulator name, driver data, parsed `regulator_init_data`, matched `device_node`, and optional `regulator_desc`. APIs are `of_get_regulator_init_data()` and `of_regulator_match()`, with stubs when `CONFIG_OF` is disabled.

## Control Flow
Regulator provider drivers pass a device node and match table to parse child regulator nodes. Matching fills each table entry with init data and node pointers. When OF is disabled, init-data lookup returns `NULL` and matching returns zero.

## Dependencies
The header depends on Device Tree types, `struct device`, `struct regulator_desc`, and `struct regulator_init_data` declarations supplied by include context and regulator framework headers.

## Integration Points
It integrates DT bindings with regulator provider registration, especially multi-regulator PMIC drivers that need to map child nodes to descriptor entries.

## Risks
Drivers must distinguish "no matches" from successful zero-return parsing in disabled-OF builds. Match names must align with DT node names or descriptor match strings, or platform constraints will not be applied.

## Test/Build Signals
Build signals include `CONFIG_OF=y/n` provider builds. Runtime signals include parsed constraints, matched node references, and probe failures or missing supplies when DT names diverge.
