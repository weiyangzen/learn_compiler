# Research: sources/linux/drivers/platform/x86/intel/int3472/Kconfig

## Purpose
This Kconfig file enables the Intel Skylake INT3472 camera power-controller support. INT3472 may represent a TPS68470 PMIC, a uP6641Q-like PMIC, or discrete GPIO power resources depending on platform firmware.

## Important APIs/Data Structures
`INTEL_SKL_INT3472` is a tristate symbol depending on ACPI, common clock, I2C, GPIOLIB, LED class, and regulator support. It selects MFD core and I2C regmap support.

## Control Flow
When enabled, the local Makefile builds three modules/objects: discrete support, TPS68470 support, and shared common helpers.

## Dependencies
The dependencies match the driver roles: ACPI enumeration, I2C PMIC access, GPIO resource mapping, clock registration, LED class privacy/strobe outputs, regulator registration, MFD child creation, and regmap for TPS68470.

## Integration Points
The help text documents ChromeOS and Windows platform behavior. ChromeOS-style TPS68470 devices require early opregion/GPIO availability; Windows-style devices require clocks, regulators, GPIO lookups, and board data for sensors.

## Risks
INT3472 firmware encodings vary by platform. Enabling as a module may be too late for ChromeOS-style opregion users if dependent devices probe earlier. Missing dependencies would break camera power sequencing.

## Test/Build Signals
Expected module family is `intel-skl-int3472`. Runtime success is indicated by INT3472 ACPI devices clearing dependencies and camera sensor drivers obtaining expected clocks, regulators, GPIOs, and LEDs.
