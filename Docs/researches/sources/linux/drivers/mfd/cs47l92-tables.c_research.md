# Research: sources/linux/drivers/mfd/cs47l92-tables.c

## Purpose

This file provides CS47L92-specific register metadata for the Madera MFD stack. It supplies revision-A patch data, 16-bit register defaults, readable and volatile register predicates, and exported regmap configurations for both SPI and I2C. Unlike the CS47L90 table file, this one applies both a 16-bit patch and a 32-bit patch.

## Important APIs/Data Structures

- `cs47l92_patch(struct madera *madera)` registers `cs47l92_reva_16_patch` on `madera->regmap` and `cs47l92_reva_32_patch` on `madera->regmap_32bit`.
- `cs47l92_reva_16_patch[]` is a `struct reg_sequence` list for standard-width CS47L92 register updates.
- `cs47l92_reva_32_patch[]` is a `struct reg_sequence` list for 32-bit patch writes, primarily in the `0x3030` to `0x31d8` address region.
- `cs47l92_reg_default[]` is the 16-bit register default table backing the MAPLE regcache.
- `cs47l92_is_adsp_memory()` allows four ADSP memory windows: `0x080000..0x082ffe`, `0x0a0000..0x0a1ffe`, `0x0c0000..0x0c1ffe`, and `0x0e0000..0x0e1ffe`.
- Readable/volatile callbacks exist for 16-bit and 32-bit maps, with the 32-bit map covering write sequencer, OTP HPDET calibration, DSP1 config/status, and ADSP memory.
- Exported configs: `cs47l92_16bit_spi_regmap`, `cs47l92_16bit_i2c_regmap`, `cs47l92_32bit_spi_regmap`, and `cs47l92_32bit_i2c_regmap`.

## Control Flow

The file is consumed by external Madera initialization code. During setup, the caller creates regmaps from the exported configs and invokes `cs47l92_patch()`. The function first applies the 16-bit patch and returns immediately if regmap reports an error. If the first stage succeeds, it applies the 32-bit patch to `madera->regmap_32bit`; failure there is logged separately and returned. After initialization, all device register access flows through regmap and is filtered by the readable and volatile callbacks.

## Dependencies

The implementation uses Linux device, module, and regmap APIs plus Madera core/register definitions. It depends on the local Madera structure exposing both `regmap` and `regmap_32bit`; a missing or uninitialized 32-bit regmap would make the second patch stage fail or crash depending on caller behavior. Register identity and ranges are coupled to `<linux/mfd/madera/registers.h>`.

## Integration Points

The exported regmap configs are selected by the CS47L92 bus/core binding for SPI or I2C. Codec and DSP subdrivers rely on these configs to decide what can be read, what should bypass cache, and what defaults should be restored by regcache. The patch function is part of chip bring-up and must run before higher-level audio, clock, DSP, interrupt, and accessory-detect features assume hardware defaults are corrected.

## Risks

The split 16-bit and 32-bit patch flow increases ordering risk: a successful first patch followed by a failed second patch leaves the device partially patched. The 32-bit map is narrower than CS47L90 and only reaches DSP1-related control ranges, so copy/paste assumptions from other Madera variants would be dangerous. Incorrect readable or volatile ranges can produce stale status, denied regmap access, or excessive bus traffic. Default-table mistakes can also be hard to see because the regcache may restore incorrect values after suspend or reset.

## Test/Build Signals

Build signals include successful compilation with the Madera headers and no unresolved exported `cs47l92_*_regmap` or `cs47l92_patch` references. Runtime signals include successful CS47L92 probe, no `"Error in applying 16-bit patch"` or `"Error in applying 32-bit patch"` logs, successful creation of both regmaps for the selected bus, and correct access to DSP1 memory/configuration, IRQ status, audio routing, clocks, and accessory-detect registers. Suspend/resume and cache-sync paths are important because this file owns the default and volatility policy.
