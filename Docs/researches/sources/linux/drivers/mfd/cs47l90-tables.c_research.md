# Research: sources/linux/drivers/mfd/cs47l90-tables.c

## Purpose

This file provides the CS47L90-specific regmap data used by the Madera MFD core. It is not an active bus driver; it is a table and policy module for the CS47L90 codec register space. It supplies the silicon revision patch sequence, the default 16-bit register cache contents, readable/volatile register predicates, and exported `regmap_config` objects for SPI and I2C access paths.

## Important APIs/Data Structures

- `cs47l90_patch(struct madera *madera)` applies `cs47l90_reva_16_patch` to `madera->regmap` with `regmap_register_patch()` and returns the first regmap error.
- `cs47l90_reva_16_patch[]` is a `struct reg_sequence` array of 16-bit register writes for revision-A behavior fixes and calibration-like values.
- `cs47l90_reg_default[]` is a large `struct reg_default` table used as the MAPLE regcache baseline for the 16-bit map.
- `cs47l90_is_adsp_memory()` identifies valid ADSP memory windows by hard-coded address ranges.
- `cs47l90_16bit_readable_register()` and `cs47l90_16bit_volatile_register()` define the 16-bit map access policy.
- `cs47l90_32bit_readable_register()` and `cs47l90_32bit_volatile_register()` define the 32-bit map access policy, including write-sequencer, OTP, DSP control/status, and ADSP memory ranges.
- Exported configs: `cs47l90_16bit_spi_regmap`, `cs47l90_16bit_i2c_regmap`, `cs47l90_32bit_spi_regmap`, and `cs47l90_32bit_i2c_regmap`.

## Control Flow

The file has no module init path. Other Madera code constructs regmaps from the exported configs, then calls `cs47l90_patch()` during device setup. The patch function registers the 16-bit patch against the main `madera->regmap`; on failure it logs to `madera->dev` and propagates the error. Runtime register operations then flow through regmap, which consults the readable and volatile callbacks before caching or accessing registers. The 32-bit callbacks fall back to `cs47l90_is_adsp_memory()` so DSP memory windows remain accessible even though they are not individually enumerated.

## Dependencies

The file depends on Linux regmap types and helpers from `<linux/regmap.h>`, device logging from `<linux/device.h>`, export macros from `<linux/module.h>`, and Madera definitions from `<linux/mfd/madera/core.h>`, `<linux/mfd/madera/registers.h>`, and local `"madera.h"`. Most register names are `MADERA_*` constants from the register header. The `struct madera` instance must provide a valid `dev` and `regmap`; the 32-bit configs are intended for a separate 32-bit regmap owned elsewhere.

## Integration Points

The exported patch function and regmap configs are the public surface of this file. The Madera bus glue or core driver selects the CS47L90 configs for the physical bus, creates 16-bit and 32-bit regmaps, and uses the patch function to load revision-specific writes. Downstream codec, DSP, GPIO, interrupt, audio routing, haptics, clocking, and accessory-detect code indirectly depends on the readable/volatile policies because they determine whether regmap permits access and whether register values are cached.

## Risks

The tables are hardware-contract data, so small address or value errors can silently misconfigure clocks, FLLs, DSP memory, interrupts, audio paths, or accessory detection. The ADSP memory ranges are hard-coded and broad; an incorrect range would either block legitimate DSP access or expose invalid addresses to regmap. Volatile classification is also sensitive: marking status registers cacheable can return stale hardware state, while marking stable registers volatile increases bus traffic and may hide cache coherency bugs. The patch only touches the 16-bit regmap, so any revision fix requiring 32-bit memory would need an explicit new path.

## Test/Build Signals

Useful build signals are successful compilation of this object with the Madera MFD configuration and no missing `MADERA_*` symbols or exported config references. Runtime signals are successful CS47L90 probe, absence of `"Error in applying 16-bit patch"` logs, valid creation of both 16-bit and 32-bit regmaps, and normal regmap access to DSP memory, IRQ status, clock, audio path, and accessory-detect registers. Cache-related regressions would likely appear as stale interrupt/status reads, failed DSP firmware interaction, or unexpected regmap access-denied errors.
