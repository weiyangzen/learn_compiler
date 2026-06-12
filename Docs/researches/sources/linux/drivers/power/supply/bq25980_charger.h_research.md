# Research: sources/linux/drivers/power/supply/bq25980_charger.h

## Purpose
This header defines the register map, bit masks, ADC conversion constants, watchdog values, and chip-specific electrical limits used by the BQ25980-family charger driver. It is the hardware contract consumed by `bq25980_charger.c`.

## Important APIs/Data Structures
The file provides register address macros from protection threshold registers through ADC result registers, status/flag/mask registers, and charger control registers. It also defines masks and bits such as `BQ25980_CHG_EN`, `BQ25980_EN_HIZ`, `BQ25980_EN_BYPASS`, OVP/OCP status masks, ADC polarity, ADC enable, and watchdog fields.

Electrical constants encode bus OCP/OVP and battery OVP/OCP defaults, minimums, maximums, offsets, and steps for BQ25980, BQ25975, and BQ25960. These constants feed `struct bq25980_chip_info` instances in the C file and are used to clamp user or DT values and translate register codes to microvolts or microamps.

## Control Flow
There is no executable control flow. The C driver includes this header, selects constants based on chip id, and uses them in regmap reads, writes, property conversion, DT validation, ADC scaling, and watchdog programming.

## Dependencies
The header depends on Linux bit macros such as `BIT()` and `GENMASK()` being available through includers. It does not include other headers itself and does not declare functions.

## Integration Points
Its register and limit definitions integrate directly with the BQ25980 power-supply driver's regmap configs, volatile-register filter, ADC readers, OVP/OCP limit setters, bypass/switched-capacitor policy, and watchdog control. The `BQ25980_MANUFACTURER` string is exposed through the charger power-supply property path.

## Risks
Every macro is a hardware ABI value. A wrong address, mask, offset, or step silently produces wrong register access or unsafe electrical thresholds. Similar but distinct BQ25980, BQ25975, and BQ25960 values make copy/paste errors plausible, especially for bypass versus switched-capacitor OVP/OCP ranges. Because the header has no type checking, all validation depends on consumers using the matching constant for the selected operating mode and chip.

## Test/Build Signals
Build signal is successful compilation of `bq25980_charger.c` with all referenced register and limit macros available. Runtime validation is indirect: accepted DT limit ranges, correct sysfs values from get-property conversions, expected ADC scaling, successful watchdog programming, and proper health/status reporting from status masks indicate the definitions match hardware behavior.
