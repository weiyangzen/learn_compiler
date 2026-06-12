# Research: sources/linux/include/linux/mfd/da9063/core.h

## Purpose
This header declares the DA9063/DA9063L MFD core interface, including child driver names, chip and variant identifiers, IRQ IDs, shared device state, and core initialization APIs.

## Important APIs/data structures
- Driver-name macros define child names for core, regulators, LEDs, watchdog, HWMON, onkey, RTC, and vibration.
- `PMIC_CHIP_ID_DA9063` identifies the chip ID value.
- `enum da9063_type` distinguishes DA9063 and DA9063L.
- `enum da9063_variant_codes` names known silicon variants AD, BB, CA, DA, and EA.
- `enum da9063_irqs` enumerates PMIC events from onkey/alarm/tick/ADC/sequence/wake/temp/comparator/regulator/DVC/VDD/warn through GPI0-GPI15.
- `struct da9063` stores device, type, variant code, flags, software power-management flag, regmap, chip IRQ, IRQ base, and regmap IRQ data.
- `da9063_device_init()` and `da9063_irq_init()` are the exported core setup APIs.

## Control flow
Bus/core probe fills `struct da9063`, calls `da9063_device_init()` with the parent IRQ, and initializes regmap IRQ handling through `da9063_irq_init()`. The core then registers named child devices; children use `struct da9063` for regmap and IRQ access.

## Dependencies
The header includes interrupt support and DA9063 register definitions. It depends on regmap/regmap-irq, MFD child registration, and DA9063 child drivers for regulators, LEDs, watchdog, HWMON, onkey, RTC, and vibration.

## Integration points
Child device names form the binding between MFD cells and child drivers. IRQ enum values must align with regmap IRQ chip tables. Variant/type fields let child drivers adjust feature support between DA9063 and DA9063L or silicon revisions.

## Risks
The included `da9063/registers.h` file is outside the requested source subset, so details of register fields are not assessed here. IRQ enum order is a hardware/software ABI inside the driver; changes require synchronized IRQ table updates. `use_sw_pm` and `flags` are generic fields whose semantics depend on implementation-side code.

## Test/build signals
Compile DA9063 core and all named children. Runtime signals include chip/variant detection, successful `da9063_device_init()` and `da9063_irq_init()`, child binding by driver-name macros, IRQ delivery for onkey/RTC/regulator/GPI events, and variant-specific feature gating.
