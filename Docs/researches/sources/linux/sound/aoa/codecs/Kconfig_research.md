# Research: sources/linux/sound/aoa/codecs/Kconfig

## Purpose
Defines selectable Apple Onboard Audio codec drivers.

## Important APIs/Data Structures
Symbols are `SND_AOA_ONYX`, `SND_AOA_TAS`, and `SND_AOA_TOONIE`.

## Control Flow
Onyx and TAS select PowerMac I2C support; Toonie is a simpler codec option without I2C selection in this file.

## Dependencies
Depends indirectly on the parent `SND_AOA` menu; Onyx/TAS select `I2C` and `I2C_POWERMAC`.

## Integration Points
Feeds `sound/aoa/codecs/Makefile` to build the matching codec modules.

## Risks
Selecting a codec without a matching layout/fabric and hardware node will not produce usable audio.

## Test/Build Signals
Config symbols should produce codec modules `snd-aoa-codec-onyx`, `snd-aoa-codec-tas`, or `snd-aoa-codec-toonie`.
