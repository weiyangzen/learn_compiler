# Research: sources/linux/sound/soc/codecs/adau7118-hw.c

## Purpose
Provides the standalone hardware-mode platform binding for the ADAU7118 8-channel PDM-to-I2S/TDM converter, where no software regmap control bus is used.

## Important APIs/Data Structures
`adau7118_probe_hw()` calls the shared `adau7118_probe()` with `map = NULL` and `hw_mode = true`. The file defines OF and platform ID match tables plus a platform driver.

## Control Flow
`module_platform_driver()` registers the driver. Probe immediately delegates to the common ADAU7118 implementation, which chooses hardware-mode DAPM widgets/routes and skips register operations that require a regmap.

## Dependencies
Depends on platform devices, OF matching, module/device-table support, and local `adau7118.h`.

## Integration Points
Matches `adi,adau7118` in standalone mode and shares the common component/DAI implementation with the I2C-controlled mode.

## Risks
Because `adau7118_dai` is a shared static object modified by software-mode probe, mixed hardware-mode and I2C-mode instances in one kernel image may need scrutiny. Hardware mode cannot program format, TDM, channel map, or decimation settings through regmap.

## Test/Build Signals
Build should link `adau7118_probe()`. Runtime success is platform probe registering a capture DAI without touching a regmap and DAPM exposing the hardware-mode AIF route.
