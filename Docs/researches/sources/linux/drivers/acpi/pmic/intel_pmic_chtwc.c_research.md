# Research: sources/linux/drivers/acpi/pmic/intel_pmic_chtwc.c

## Purpose
Implements Cherry Trail Whiskey Cove PMIC power opregion support and a PMIC-specific MIPI sequence executor, while intentionally leaving the thermal opregion unsupported due to missing documentation.

## Important APIs/Data Structures
The large static `power_table` maps AML offsets to Whiskey Cove control registers. Runtime callbacks are `intel_cht_wc_pmic_get_power()`, `intel_cht_wc_pmic_update_power()`, and `intel_cht_wc_exec_mipi_pmic_seq_element()`, stored in `intel_cht_wc_pmic_opregion_data`.

## Control Flow
The builtin platform driver binds to `cht_wcove_region`, grabs the parent `intel_soc_pmic` regmap, and installs the shared Intel PMIC framework with only power-table support. AML power accesses use simple regmap bit tests/updates, while display-related PMIC MIPI sequence elements are translated into a synthetic 16-bit register address `(i2c << 8 | reg)` and written through regmap.

## Dependencies
Depends on the shared Intel PMIC framework, the Intel SoC PMIC regmap backend, and LPAT conversion stubs. It assumes the combined-address regmap view created by the parent Whiskey Cove MFD layer.

## Integration Points
Integrates with AML through the shared power/register handlers and with display initialization through `exec_mipi_pmic_seq_element`. It is explicitly not a DPTF/thermal backend.

## Risks
Missing thermal support is a deliberate functional gap. The custom MIPI path rejects oversized I2C/register addresses and relies on a particular regmap address encoding, so parent-regmap behavior must stay compatible.

## Test/Build Signals
Expected runtime signals are successful power-opregion behavior and successful PMIC MIPI writes for display panels. Thermal AML access is not expected to be serviced by this backend.
