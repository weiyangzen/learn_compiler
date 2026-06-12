# Research: sources/linux/drivers/mfd/intel_soc_pmic_crc.c

## Purpose
This I2C driver supports the Intel Crystal Cove PMIC. It creates a regmap IRQ domain, registers Bay Trail or Cherry Trail specific child devices, and provides a PWM lookup used by graphics backlight support.

## Important APIs/Data Structures
`crystal_cove_config` selects IRQ flags, child cells, regmap config, and IRQ chip. Separate child arrays are used for Bay Trail and Cherry Trail. `crc_pwm_lookup` maps `crystal_cove_pwm` to the Intel graphics device backlight consumer.

## Control Flow
Probe chooses a config based on `soc_intel_is_byt()`, allocates PMIC state, initializes an I2C regmap, adds the regmap IRQ chip, enables IRQ wake, adds the PWM lookup table, updates the IRQ domain bus token, and registers children. Remove drops the PWM table and removes child devices.

## Dependencies
It depends on I2C, ACPI/I2C device tables, regmap, regmap IRQ, MFD core, Intel SoC platform detection, PWM lookup, and IRQ wake support.

## Integration Points
It matches ACPI ID `INT33FD` and I2C ID `intel_soc_pmic_crc`. Child devices include Crystal Cove power, thermal, charger, GPIO, PMIC-region, and PWM functions depending on SoC.

## Risks
Adding the PWM table before MFD registration requires explicit removal on error and remove. Domain bus token changes distinguish PMIC IRQ domains from GPIO/charger domains.

## Test/Build Signals
Runtime signals include IRQ wake warning only when unsupported, visible Crystal Cove child devices, active PWM lookup for graphics, and clean remove unwinding.
