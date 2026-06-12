# Research: sources/linux/drivers/leds/leds-aw200xx.c

## Purpose
This I2C driver supports Awinic AW20036/AW20054/AW20072/AW20108 LED matrix controllers. It exposes individual matrix LEDs as LED class devices and provides a per-LED dim sysfs attribute.

## Important APIs/Data Structures
`struct aw200xx_chipdef` describes chip dimensions and register layout. `struct aw200xx` owns regmap, enable regulator, chip definition, display rows, and LED array. `struct aw200xx_led` embeds `led_classdev`, matrix source index, imax value, dim value, and chip pointer. Regmap range configuration maps paged/current-register addressing.

## Control Flow
Probe selects the chip definition, enables the regulator, initializes regmap, resets and checks chip ID, parses firmware in `aw200xx_probe_fw()`, configures global current with `aw200xx_set_imax()`, initializes the chip, registers each LED with extra `dim` attributes, and adds cleanup actions. Brightness writes map logical source numbers to PWM registers. The `dim` attribute reads/writes per-LED scaling registers.

## Dependencies
It depends on I2C, regmap ranges/access tables, regulators, firmware properties such as matrix rows and LED sources, LED class, and devres cleanup actions.

## Integration Points
Firmware compatible data selects the chip definition; child LED nodes define matrix positions and current constraints. User space uses standard brightness plus the driver-specific `dim` attribute per LED.

## Risks
Matrix source mapping and display-row validation are critical; bad firmware can address nonexistent LEDs. Global current conversion must choose hardware-supported IMAX values without overdriving outputs. The custom `dim` ABI is driver-specific and must remain stable.

## Test/Build Signals
Build with I2C/regmap/regulator/LED support. Runtime signals are regulator enable/disable, chip ID match, firmware row/source validation, correct number of LED devices, PWM brightness writes, dim sysfs validation, and cleanup actions disabling/resetting hardware.
