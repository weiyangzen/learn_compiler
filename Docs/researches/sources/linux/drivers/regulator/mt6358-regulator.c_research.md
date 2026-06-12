# Research: sources/linux/drivers/regulator/mt6358-regulator.c

## Purpose
This file implements the regulator child driver for MediaTek MT6358 and MT6366 PMIC variants. It exposes buck, LDO, fixed-voltage, and variant-specific rails through the regulator framework using the parent MT6397-family MFD regmap.

## Important APIs/Data Structures
`struct mt6358_regulator_info` wraps a descriptor with status, mode, and DA voltage selector metadata. Macros build MT6358 and MT6366 descriptor variants for bucks, LDOs, linear LDOs, and fixed rails. Sparse selector arrays plus linear ranges describe many LDO voltage tables. `mt6358_buck_ops`, `mt6358_volt_range_ops`, `mt6358_volt_table_ops`, and `mt6358_volt_fixed_ops` combine generic regmap helpers with custom status and mode callbacks.

## Control Flow
`mt6358_regulator_probe()` reads the parent `mt6397_chip_id` to choose the MT6358 or MT6366 descriptor array, synchronizes VCN33 settings through `mt6358_sync_vcn33_setting()`, then registers each descriptor with the parent regmap. Runtime buck status reads QI/status fields, mode callbacks map regulator framework modes to PMIC mode fields, and voltage selectors use generic regmap helpers with descriptor-specific ranges/tables.

## Dependencies
The driver depends on MT6358 register headers, MT6397 MFD core, regulator core, regmap, OF helpers, platform driver support, and a dt-bindings regulator header for mode definitions.

## Integration Points
It binds platform ID `mt6358-regulator`, but supports both MT6358 and MT6366 through the parent chip ID. Regulator child matching uses descriptor `of_match` strings and parent MFD regmap. `mt6358_sync_vcn33_setting()` is a hardware-integration step that aligns VCN33 configuration before consumers use the rails.

## Risks
Variant selection by parent chip ID must be correct; unsupported IDs abort probe. Descriptor arrays are separate but share operation logic, so variant-specific masks and voltage tables must be kept accurate. The VCN33 synchronization routine writes PMIC settings during probe and can abort registration. Sparse selector tables require careful selector validation.

## Test/Build Signals
Build tests should include MT6358/MT6366 headers, MT6397 MFD, regmap, regulator, OF, and platform support. Probe tests should cover supported and unsupported chip IDs, VCN33 sync failures, registration of both variant arrays, buck mode/status operations, and table-backed LDO voltage mapping.
