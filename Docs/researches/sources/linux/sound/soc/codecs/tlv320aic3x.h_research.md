# Research: sources/linux/sound/soc/codecs/tlv320aic3x.h

## Purpose
`tlv320aic3x.h` is the private shared header for TLV320AIC3x codec-family bus wrappers and the common driver. It defines model constants, exported shared-driver prototypes, register addresses, bit masks, route flags, headset/GPIO enums, and mic-bias voltage values.

## Important APIs/Data Structures
- `AIC3X_MODEL_*` constants identify AIC3X, AIC33, AIC3007, AIC3104, and AIC3106 variants.
- `aic3x_regmap`, `aic3x_probe()`, and `aic3x_remove()` are declared for bus wrappers.
- Register constants cover reset, PLL, data interface, ADC/DAC, analog routes, GPIO/IRQ, AGC, and output stages.
- Bit definitions encode master clocking, PLL fields, route enable, mute/power controls, MICBIAS, common-mode voltage, and clock sources.
- Enums describe headset detection debounce/mode, GPIO functions, and mic-bias voltage.

## Control Flow
The header has no executable flow. It controls behavior indirectly by defining the register interface used by `tlv320aic3x.c` for power sequencing, PLL setup, DAI programming, DAPM routing, and platform configuration.

## Dependencies
- Consumers need kernel type definitions for `kernel_ulong_t`, `struct device`, and `struct regmap_config`.
- Bit values assume the TLV320AIC3x page 0 register map and selected model variants.

## Integration Points
- I2C and SPI wrappers use model constants and common probe/remove declarations.
- The main codec driver uses register names and masks throughout controls, DAPM, DAI ops, and power management.
- Platform or machine code may depend on the headset/GPIO/mic-bias semantic constants through related headers or board data patterns.

## Risks
- Many constants are raw numeric encodings; mistakes are compile-clean but produce silent hardware misconfiguration.
- The header covers multiple variants with overlapping register meanings, so model-specific code must guard features carefully.
- Misspellings in comments and legacy names increase maintenance friction but do not affect generated code.

## Test/Build Signals
- Compile coverage comes from building both I2C/SPI wrappers and the common AIC3x driver.
- Runtime validation is indirect through correct PLL programming, DAPM routing, GPIO function setup, mic-bias level selection, and variant-specific output behavior.
