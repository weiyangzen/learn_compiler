# Research: sources/linux/drivers/acpi/pmic/intel_pmic_xpower.c

## Purpose
Implements XPower AXP288 PMIC ACPI opregion support, including power control, thermal sampling with AXP288-specific TS-current handling, MIPI PMIC sequence execution, and a dummy GPIO opregion install required by firmware.

## Important APIs/Data Structures
Static `power_table` and `thermal_table` map AML offsets to AXP288 rails and GPADC-based thermal sensors. Key callbacks are `intel_xpower_pmic_get_power()`, `intel_xpower_pmic_update_power()`, `intel_xpower_pmic_get_raw_temp()`, `intel_xpower_exec_mipi_pmic_seq_element()`, and `intel_xpower_lpat_raw_to_temp()`.

## Control Flow
Probe first installs a no-op ACPI GPIO address-space handler on the parent device, then calls the shared Intel PMIC installer with the XPower callback table. Power and MIPI writes block P-unit I2C access through `iosf_mbi_block_punit_i2c_access()`. Thermal reads temporarily switch the TS current source to on-demand, wait for the analog path to settle, read the GPADC, and restore the previous current-source mode; LPAT conversion then clamps raw values to the table range before translating to temperature.

## Dependencies
Depends on the AXP20x MFD regmap, IOSF MBI arbitration with the P-unit, the shared Intel PMIC framework, and ACPI GPIO/opregion registration APIs.

## Integration Points
Acts as the ACPI-facing backend for AXP288-based tablets and also satisfies firmware expectations for a GPIO address space even though the handler itself always returns `AE_OK`.

## Risks
The TS-current source choreography is timing-sensitive and coupled to charger/fuel-gauge behavior. Failing to block P-unit I2C access or to restore current-source state can cause subtle PMIC communication or sensor regressions.

## Test/Build Signals
Successful probe requires both GPIO handler installation and shared opregion installation. Runtime validation includes successful AML power/thermal operations and lack of `Unexpected i2c-addr` errors from the MIPI path.
