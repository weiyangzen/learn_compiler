# Research: sources/linux/sound/soc/codecs/max98373-sdw.h

## Purpose
This header defines the SoundWire-specific register addresses for MAX98373 control and data ports. It supplements the common amplifier register map in `max98373.h` for the SoundWire transport implementation.

## Important APIs/Data Structures
There are no functions or structures. The file exports register address macros for SoundWire Slave Control Port registers, Data Port 1 registers, and Data Port 3 registers. The naming distinguishes base port registers from bank 0 and bank 1 channel/sample/offset/HCTRL/block control registers.

## Control Flow
The header has no executable control flow. Its macros are consumed by `max98373-sdw.c` in register defaults, regmap readable/volatile ranges, and SoundWire initialization logic.

## Dependencies
It includes `max98373.h`, tying the SoundWire register definitions to the common MAX98373 register and private-state definitions. It depends on C preprocessor include guards to avoid duplicate definitions.

## Integration Points
`max98373-sdw.c` uses these macros for the `max98373_reg` defaults, for the `max98373_readable_register()` and `max98373_volatile_reg()` switch ranges, and for SoundWire data port setup. The macros form the contract between the SoundWire bus code and the shared MAX98373 codec controls.

## Risks
These constants are hardware ABI. Any incorrect address or range naming can make regmap cache defaults, volatile handling, or SoundWire port programming target the wrong register. Because the header only defines raw addresses, semantic validation happens in the implementation.

## Test/Build Signals
Compile success of `max98373-sdw.c` is the primary build signal. Runtime confidence comes from successful SoundWire enumeration and functioning DP1 playback/DP3 capture paths, since those paths depend directly on these address definitions.
