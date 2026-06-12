# Research: sources/linux/drivers/mfd/cs47l15-tables.c

## Purpose
This file provides CS47L15-specific Madera regmap data: a revision patch, default register values, readable/volatile register filters, ADSP memory range handling, and exported 16-bit and 32-bit I2C/SPI regmap configurations. It is table-centric and supplies data used by the broader Madera MFD/core drivers rather than probing hardware directly.

## Important APIs and Data Structures
`cs47l15_reva_16_patch` is a 16-bit register patch applied by `cs47l15_patch()`. `cs47l15_reg_default` is the large default table used by the 16-bit control regmaps. `cs47l15_is_adsp_memory()` recognizes packed ADSP memory address ranges. Separate readable and volatile callbacks exist for 16-bit control registers and 32-bit DSP/register windows.

The exported regmap configs are `cs47l15_16bit_spi_regmap`, `cs47l15_16bit_i2c_regmap`, `cs47l15_32bit_spi_regmap`, and `cs47l15_32bit_i2c_regmap`. SPI configs include 16 pad bits; both 32-bit configs use `reg_stride = 2`, `val_bits = 32`, and Maple cache. The 16-bit configs include register defaults and use `MADERA_INTERRUPT_RAW_STATUS_1` as the maximum register.

## Control Flow
The only active function is `cs47l15_patch()`, which registers the Rev A 16-bit patch against `madera->regmap` and logs an error on failure. All other behavior is callback-based: regmap invokes readable/volatile predicates to decide whether accesses and cache policy are valid. The 16-bit readable switch covers the main control surface, including clocking, haptics, accessory detection, input/output paths, AIFs, mixers, DSP controls, GPIOs, and IRQ registers. The 16-bit volatile switch marks reset/status/IRQ and selected control/status registers as non-cacheable. The 32-bit callbacks expose write sequencer, OTP calibration, DSP configuration/error windows, and ADSP memory as readable and volatile.

## Dependencies
The file depends on Linux regmap, module support, device logging, and Madera MFD register/core headers. It also includes local `madera.h` for CS47L15 integration declarations. It does not depend on bus frameworks directly; bus/core code imports the exported regmap configs.

## Integration Points
Madera core or bus drivers use the exported regmap configs when instantiating CS47L15 register maps over SPI or I2C. The patch function is called by device-specific initialization to apply revision-specific register fixes. Downstream codec, DSP, haptics, GPIO, and IRQ logic depend on the readable/volatile filters matching the hardware map so regmap caching is correct.

## Risks
The file duplicates a large amount of hardware register knowledge in switch statements and default tables; omissions can make valid registers inaccessible or incorrectly cached. The split 16-bit and 32-bit regmaps must be used for the correct register windows and bus type. ADSP memory is treated as volatile, which avoids stale cache data but can be expensive. Patch application errors abort only the patch function, so callers must propagate failures appropriately.

## Test/Build Signals
Build signals include successful export of all four regmap configs and `cs47l15_patch()`. Runtime signals include successful Rev A patch registration, valid regmap access over both 16-bit control and 32-bit DSP windows, expected cache behavior for IRQ/status registers, readable ADSP memory ranges, and no regmap access denials for registers used by CS47L15 child drivers.
