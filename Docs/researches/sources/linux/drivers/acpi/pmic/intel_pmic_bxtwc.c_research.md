# Research: sources/linux/drivers/acpi/pmic/intel_pmic_bxtwc.c

## Purpose
Implements the Broxton Whiskey Cove PMIC-specific address maps and callback logic used by the shared Intel PMIC opregion framework.

## Important APIs/Data Structures
Large static `power_table` and `thermal_table` arrays map AML opregion offsets to PMIC control and thermal registers. PMIC-specific callbacks are `intel_bxtwc_pmic_get_power()`, `intel_bxtwc_pmic_update_power()`, `intel_bxtwc_pmic_get_raw_temp()`, `intel_bxtwc_pmic_update_aux()`, `intel_bxtwc_pmic_get_policy()`, and `intel_bxtwc_pmic_update_policy()`. These are packaged into `intel_bxtwc_pmic_opregion_data`.

## Control Flow
The builtin platform driver probes `bxt_wcove_region`, fetches the parent `intel_soc_pmic` regmap, and installs the shared opregion handlers with the BXT Whiskey Cove callback table. AML accesses then route through the shared framework into these per-PMIC helpers for regulator state, ADC-based temperature conversion, AUX threshold programming, and policy-bit access.

## Dependencies
Depends on `intel_pmic.c` for handler installation, `intel_soc_pmic` MFD state for the regmap, and LPAT conversion for thermal values. The thermal raw conversion uses BXT-specific ADC encoding and current-source interpretation.

## Integration Points
This file is only the hardware-specific backend; its public effect comes through the shared power/thermal/register ACPI opregions. Driver binding is by platform-device name rather than ACPI HID.

## Risks
Correctness depends on the extensive hand-authored address tables and on BXT-specific ADC math. A bad register map would misroute AML power or thermal requests with no additional abstraction layer catching the mismatch.

## Test/Build Signals
Successful probe means the shared installer accepted the parent ACPI handle and regmap. Runtime evidence is correct regulator toggling and thermal/policy behavior from AML clients plus absence of regmap I/O failures.
