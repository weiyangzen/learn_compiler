# Research: sources/linux/drivers/acpi/pmic/intel_pmic_bytcrc.c

## Purpose
Provides Bay Trail Crystal Cove PMIC-specific mappings and callbacks for the shared Intel PMIC ACPI opregion framework.

## Important APIs/Data Structures
Static `power_table` and `thermal_table` describe which AML offsets correspond to Bay Trail PMIC rails and temperature/policy registers. Core callbacks are `intel_crc_pmic_get_power()`, `intel_crc_pmic_update_power()`, `intel_crc_pmic_get_raw_temp()`, `intel_crc_pmic_update_aux()`, `intel_crc_pmic_get_policy()`, and `intel_crc_pmic_update_policy()`.

## Control Flow
The builtin driver probes the Bay Trail PMIC platform device, grabs the parent `intel_soc_pmic` regmap, and installs the generic handlers with `intel_crc_pmic_opregion_data`. Runtime ACPI reads/writes then use Bay Trail-specific semantics: power control must force `PWR_SOURCE_SELECT`, thermal reads stitch together 10-bit values across two registers, and policy updates temporarily unlock `PMIC_A0LOCK_REG`.

## Dependencies
Depends on the shared Intel PMIC framework, the Bay Trail PMIC regmap from the Intel SoC PMIC MFD layer, and LPAT conversion support. It also encodes a generic MIPI PMIC I2C address `0x6e` for the shared MIPI helper.

## Integration Points
Acts as the Bay Trail backend for AML power/thermal opregions and for display-related PMIC sequence execution through the shared helper.

## Risks
Several rails are intentionally undocumented/commented out, so AML functionality only covers the known subset. The policy update path manipulates a lock register around writes; failures there can leave firmware-facing thermal policy state inconsistent.

## Test/Build Signals
Probe success and working ACPI opregions are the main runtime signals. Failures would show as regmap read/write errors, inability to update policy, or missing PMIC MIPI transactions for consumers using the shared helper.
