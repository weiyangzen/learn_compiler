# Research: sources/linux/sound/soc/codecs/adav80x.h

## Purpose
Declares the bus-facing interface and clock/PLL identifiers for shared ADAV80x codec support.

## Important APIs/Data Structures
Exports `adav80x_regmap_config` and `adav80x_bus_probe()`. Defines `enum adav80x_pll_src`, `enum adav80x_pll`, and `enum adav80x_clk_src`, including input clocks and SYSCLK output IDs.

## Control Flow
No executable flow exists. Bus wrappers include this header to initialize a regmap and hand control to the common ASoC component.

## Dependencies
Depends on Linux regmap declarations and forward-declared `struct device`.

## Integration Points
Included by ADAV801 SPI, ADAV803 I2C, and common ADAV80x implementation files. Machine-driver-visible clock IDs are interpreted by the common component `set_sysclk`/`set_pll` handlers.

## Risks
Clock enum values are programmed directly into register field macros in the implementation; changing values can alter hardware routing. The overlapping value `ADAV80X_CLK_XTAL` and `ADAV80X_CLK_SYSCLK1` is intentional by context but easy to misuse.

## Test/Build Signals
Successful compilation of bus wrappers validates the probe/config declarations. Runtime tests should exercise both input clock IDs and SYSCLK output IDs to catch enum misuse.
