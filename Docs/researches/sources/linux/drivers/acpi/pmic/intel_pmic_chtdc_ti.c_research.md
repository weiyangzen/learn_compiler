# Research: sources/linux/drivers/acpi/pmic/intel_pmic_chtdc_ti.c

## Purpose
Implements Dollar Cove TI PMIC-specific opregion mappings for Cherry Trail systems, including both power and thermal address spaces.

## Important APIs/Data Structures
`chtdc_ti_power_table` and `chtdc_ti_thermal_table` map AML offsets to LDO and ADC-related registers. Callbacks are `chtdc_ti_pmic_get_power()`, `chtdc_ti_pmic_update_power()`, and `chtdc_ti_pmic_get_raw_temp()`, packaged in `chtdc_ti_pmic_opregion_data`.

## Control Flow
The builtin platform driver probes `chtdc_ti_region`, obtains the parent `intel_soc_pmic` regmap, and installs the shared Intel PMIC opregion handlers. After successful installation it calls `acpi_dev_clear_dependencies()` on the parent companion device so ACPI devices waiting on the PMIC can be re-enumerated.

## Dependencies
Depends on the shared Intel PMIC framework, Intel SoC PMIC regmap access, LPAT conversion, and ACPI dependency tracking. Thermal reads use big-endian 16-bit bulk reads and mask to the PMIC's 10-bit value format.

## Integration Points
Provides AML-visible PMIC power and thermal behavior for systems using the Dollar Cove TI variant and additionally participates in ACPI dependency unblocking after probe.

## Risks
The dependency-clear side effect means probe ordering matters; a failed or partial install can leave dependent devices blocked. Thermal coverage is limited to the documented table entries rather than a generic discovery model.

## Test/Build Signals
Probe success should be followed by dependent ACPI devices becoming eligible to bind. Runtime issues would appear as regmap bulk-read failures, missing opregion responses, or dependent devices that never re-enumerate.
