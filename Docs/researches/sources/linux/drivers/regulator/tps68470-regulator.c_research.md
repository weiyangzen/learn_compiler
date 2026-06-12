# Research: sources/linux/drivers/regulator/tps68470-regulator.c

## Purpose
This file registers voltage regulators for the TPS68470 PMIC used by camera-related ACPI/platform designs. It exposes CORE, ANA, VCM, VIO, VSIO, AUX1, and AUX2 rails and coordinates the CORE buck with the PMIC PLL clock.

## Important APIs and Data Structures
- `struct tps68470_regulator_data` stores the `tps68470-clk` clock required by the CORE regulator.
- `TPS68470_REGULATOR()` builds static `regulator_desc` entries.
- `regulators[]` is the descriptor table indexed by TPS68470 regulator ID.
- `tps68470_regulator_ops` wraps regmap voltage operations with custom enable and disable callbacks.
- `tps68470_always_on_reg_ops` omits enable/disable for VIO, which is treated as always on.

## Control Flow
Probe allocates driver data, obtains the `tps68470-clk`, and uses the parent device regmap as the register backend. It iterates over `TPS68470_NUM_REGULATORS`, optionally applies platform init data, and calls `devm_regulator_register()` for each descriptor.

Runtime enable first prepares and enables the PLL clock for the CORE regulator, then enables the rail through the regmap helper. Disable mirrors that by disabling the clock for CORE before clearing the regulator enable bit. Non-CORE regulators use the same callbacks but skip clock operations.

## Dependencies
- Parent TPS68470 MFD regmap from `dev_get_drvdata(dev->parent)`.
- Clock provider exposing `tps68470-clk`.
- Optional `struct tps68470_regulator_platform_data` with per-rail init data.
- Regulator framework linear-range and regmap helpers.

## Integration Points
- Platform driver name is `tps68470-regulator`.
- The driver uses `subsys_initcall()` so built-in regulator setup happens before camera sensor drivers that consume the rails.
- Rail constraints can come from ACPI/platform data rather than a device-tree regulators subtree.

## Risks
- `tps68470_regulator_disable()` disables the CORE clock before disabling the CORE regulator bit; hardware sequencing assumptions should be checked on real PMICs.
- Probe fails if the clock is absent, even if only non-CORE rails would be used.
- VSIO has a documented relationship with VIO when the sensor I2C daisy chain is used, but the driver does not enforce equal voltages.
- VIO has no enable state operations, so status control depends entirely on constraints and hardware defaults.

## Test and Build Signals
- Build requires the TPS68470 MFD header, clock framework, and regulator framework.
- Probe should be tested with and without platform init data.
- CORE enable/disable tests should verify `tps68470-clk` reference counting and regulator state.
- Camera stack boot tests should confirm the `subsys_initcall()` ordering is early enough for sensor consumers.
