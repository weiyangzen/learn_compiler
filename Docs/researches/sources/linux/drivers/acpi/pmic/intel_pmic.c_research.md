# Research: sources/linux/drivers/acpi/pmic/intel_pmic.c

## Purpose
Supplies the shared Intel ACPI PMIC operation-region framework. It installs ACPI address-space handlers for power, thermal, and raw register access and delegates PMIC-specific register semantics to per-platform callback tables.

## Important APIs/Data Structures
`struct intel_pmic_opregion` owns a mutex, optional LPAT conversion table, regmap, PMIC callback table, and temporary register-access context. `struct intel_pmic_opregion_data` from `intel_pmic.h` defines the PMIC-specific operations and address mapping tables. Exported APIs are `intel_pmic_install_opregion_handler()` and `intel_soc_pmic_exec_mipi_pmic_seq_element()`.

## Control Flow
`intel_pmic_install_opregion_handler()` allocates per-device state, fetches LPAT data, and conditionally installs power and thermal opregion handlers plus the always-present raw-register opregion handler. ACPI reads/writes then arrive in `intel_pmic_power_handler()`, `intel_pmic_thermal_handler()`, or `intel_pmic_regs_handler()`, which validate width/value constraints, map AML opregion offsets to PMIC registers via `pmic_get_reg_bit()`, and call platform-specific `get_*`/`update_*` hooks under a mutex. `intel_soc_pmic_exec_mipi_pmic_seq_element()` is a global helper used by display code to push PMIC-specific MIPI sequence elements through either a custom callback or a generic regmap path.

## Dependencies
Depends on ACPI address-space handler APIs, regmap, Intel SoC PMIC MFD data, and LPAT conversion helpers. The global `intel_pmic_opregion` pointer means only one active shared PMIC opregion context is expected for `exec_mipi_pmic_seq_element()`.

## Integration Points
Variant drivers in the same directory build their own `intel_pmic_opregion_data` and call `intel_pmic_install_opregion_handler()` from platform-driver probe. AML opregions with IDs `0x8d`, `0x8c`, and `0x8f` become backed by this framework.

## Risks
The framework assumes platform callback tables are correct and complete for the exposed addresses. The global singleton used by the MIPI helper is a scalability constraint if multiple compatible PMIC opregions ever coexist.

## Test/Build Signals
Link-time signal is the exported symbols used by variant drivers and external display code. Runtime signals are successful ACPI handler installation, correct AML read/write behavior, and warnings such as `No PMIC registered` or `Unexpected i2c-addr` from the MIPI path.
