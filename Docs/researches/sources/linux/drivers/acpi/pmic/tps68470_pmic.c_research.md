# Research: sources/linux/drivers/acpi/pmic/tps68470_pmic.c

## Purpose
Implements ACPI opregion support for the TI TPS68470 PMIC used around camera modules, exposing AML-controlled power rails, regulator values, clock configuration, and clock frequencies through dedicated opregion IDs.

## Important APIs/Data Structures
`struct tps68470_pmic_table` maps AML word offsets to registers and masks. `struct tps68470_pmic_opregion` stores the regmap and mutex. Separate static tables cover power, VR values, clock frequency fields, and clock control fields. The core helper is `tps68470_pmic_common_handler()`, with thin wrappers for the four opregion IDs.

## Control Flow
Probe fetches the parent regmap and ACPI handle, allocates `tps68470_pmic_opregion`, and installs four address-space handlers: power (`0xB0`), VR value (`0xB1`), clock (`0xB2`), and clock frequency (`0xB3`). Each handler validates 32-bit accesses, resolves the AML address into a table entry with `pmic_get_reg_bit()`, optionally validates write values against the field mask, then performs the read or masked update under the opregion mutex.

## Dependencies
Depends on the TPS68470 MFD register definitions, platform device plumbing, regmap, and ACPI address-space handler APIs. Unlike the Intel-family PMIC files, it is fully standalone and does not use `intel_pmic.c`.

## Integration Points
Binds as a builtin platform driver named `tps68470_pmic_opregion` and serves AML consumers on Intel camera platforms that describe this PMIC via custom opregion IDs instead of the Intel PMIC IDs.

## Risks
Address decoding assumes addresses are dense 4-byte slots into the tables; AML and table order must stay aligned. The probe error path must unwind multiple handlers correctly, and the file only exposes the explicitly tabled fields rather than a generic register opregion.

## Test/Build Signals
Probe success is the main signal and requires a valid parent regmap and ACPI handle. Runtime validation is successful AML reads/writes of power, voltage, and clock fields without `AE_BAD_PARAMETER` or handler-install failures.
