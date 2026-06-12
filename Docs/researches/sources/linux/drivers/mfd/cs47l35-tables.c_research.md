# Research: sources/linux/drivers/mfd/cs47l35-tables.c

## Purpose
This file supplies the CS47L35-specific register metadata used by the Madera MFD bus drivers. It defines the silicon patch sequence, default 16-bit register cache contents, register readability and volatility predicates, and exported regmap configurations for SPI and I2C access to both 16-bit control registers and 32-bit DSP/register-memory windows.

## Important APIs/Data Structures
`cs47l35_patch(struct madera *madera)` is the exported patch entry point. It registers `cs47l35_reva_16_patch[]` against `madera->regmap` with `regmap_register_patch()` and reports failures through `dev_err()`.

`cs47l35_reg_default[]` is a large `struct reg_default` table for the 16-bit register map. It seeds `REGCACHE_MAPLE` with reset/default values for clocks, FLL, input and output paths, AIFs, mixers, DSP routing, effects, GPIOs, IRQ masks, and related codec control registers.

`cs47l35_is_adsp_memory()` identifies readable/volatile 32-bit ADSP memory address windows. The 16-bit predicate pair, `cs47l35_16bit_readable_register()` and `cs47l35_16bit_volatile_register()`, enumerates ordinary codec control/status registers. The 32-bit predicate pair, `cs47l35_32bit_readable_register()` and `cs47l35_32bit_volatile_register()`, allows write-sequencer entries, OTP headphone-detect calibration registers, DSP1 through DSP3 control windows, and the ADSP memory ranges.

The exported `struct regmap_config` objects are `cs47l35_16bit_spi_regmap`, `cs47l35_16bit_i2c_regmap`, `cs47l35_32bit_spi_regmap`, and `cs47l35_32bit_i2c_regmap`. SPI configs include 16 pad bits; 32-bit configs use `reg_stride = 2`; all use big-endian register and value formatting.

## Control Flow
There is no probe routine in this file. Bus-specific Madera code chooses one of the exported regmap configs when instantiating the device, then the Madera core later calls `cs47l35_patch()` for the CS47L35 device type. The patch function performs a single 16-bit regmap patch registration and returns the regmap error code directly.

At runtime, regmap calls the readable and volatile callbacks before register access or cache decisions. The 16-bit callbacks use switch tables over named Madera and CS47L35 register constants. The 32-bit callbacks first accept fixed register ranges for the write sequencer, OTP calibration, and DSP1-DSP3 configuration/scratch registers, then delegate all other decisions to `cs47l35_is_adsp_memory()`.

## Dependencies
The file depends on Linux regmap, device logging, module symbol export support, the Madera core `struct madera`, and Madera/CS47L35 register definitions from `<linux/mfd/madera/core.h>`, `<linux/mfd/madera/registers.h>`, and local `madera.h`. The `ARRAY_SIZE`, `REGCACHE_MAPLE`, `REGMAP_ENDIAN_BIG`, `struct reg_sequence`, `struct reg_default`, and `struct regmap_config` contracts are central to its behavior.

## Integration Points
`madera-spi.c` consumes the SPI regmap configs for CS47L35, and `madera-i2c.c` consumes the I2C variants. `madera-core.c` selects `cs47l35_patch()` when probing a CS47L35 and uses the initialized regmaps as the parent transport for child MFD devices such as codec, GPIO, pinctrl, extcon, and IRQ support.

The register tables are also an integration contract with the ALSA SoC codec layer and other child drivers: if a child accesses a register not marked readable, regmap may reject the operation; if a changing status register is not marked volatile, cached values can become stale.

## Risks
The tables are hand-maintained hardware metadata, so omissions or wrong ranges can create subtle failures: inaccessible registers, stale status bits, incorrect cache defaults after reset, or patch writes to the wrong register width. The 32-bit ADSP memory windows are especially sensitive because they are broad address ranges rather than individual symbolic registers.

`cs47l35_patch()` applies only the `reva` 16-bit patch and does not branch on `madera->rev`; that is intentional only if all supported CS47L35 revisions share the same sequence. Adding a new revision would need a deliberate review of patch selection and register defaults.

## Test/Build Signals
Build coverage should confirm that all exported symbols match declarations in `drivers/mfd/madera.h`, all register constants resolve, and the file links with the Madera SPI/I2C/core objects. Runtime signals include successful regmap initialization for 16-bit and 32-bit maps, `cs47l35_patch()` returning zero, no regmap access-denied errors for expected codec paths, correct cache sync after reset or suspend/resume, and live status/IRQ/DSP memory reads bypassing stale cache behavior.
