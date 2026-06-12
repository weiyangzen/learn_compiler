# Research: sources/linux/arch/arm/mach-omap2/i2c.c

## Purpose
This file implements the special reset sequence required by OMAP I2C modules. Older OMAP I2C hardware needs the module disabled before soft reset and re-enabled before polling reset completion.

## Important APIs/Data Structures
The only exported function is `omap_i2c_reset(struct omap_hwmod *oh)`. Important local constants are `I2C_EN`, `OMAP2_I2C_CON_OFFSET`, and `OMAP4_I2C_CON_OFFSET`.

## Control Flow
`omap_i2c_reset()` selects the correct `I2C_CON` offset based on SoC family, clears the `I2C_EN` bit to disable the controller, calls `omap_hwmod_softreset()`, sets `I2C_EN` again, and then polls the module `SYSS_RESETDONE` bit with `omap_test_timeout()`. It logs either a warning or a debug message and always returns `0`.

## Dependencies
It depends on `soc.h`, `omap_hwmod.h`, `omap_device.h`, `prm.h`, `common.h`, and `i2c.h`. It also relies on hwmod class metadata to locate `syss_offs`.

## Integration Points
The hwmod layer can use this helper as a custom reset routine for I2C IP blocks. `common.h` includes `i2c.h`, making the helper visible to broader machine code.

## Risks
Like `hdq1w.c`, the function reports timeout only through logging and still returns `0`, so callers do not get a hard failure signal. The SoC-family check is also important because the `I2C_CON` offset differs between OMAP2/3/AM35xx and newer layouts.

## Test/Build Signals
Build signals are successful linkage with hwmod support. Runtime confidence comes from successful I2C resets without timeout warnings and correct controller behavior afterward.
