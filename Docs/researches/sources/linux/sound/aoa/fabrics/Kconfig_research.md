# Research: sources/linux/sound/aoa/fabrics/Kconfig

## Purpose
Defines the AOA layout-id fabric option.

## Important APIs/Data Structures
`SND_AOA_FABRIC_LAYOUT` is a tristate that selects `SND_AOA_SOUNDBUS` and `SND_AOA_SOUNDBUS_I2S`.

## Control Flow
Enabling the option builds the module that connects codecs, GPIOs, and soundbus devices based on device-tree layout IDs.

## Dependencies
Depends on the parent AOA menu; selects soundbus and I2S support.

## Integration Points
Feeds `sound/aoa/fabrics/Makefile` and ensures lower bus layers are present.

## Risks
The fabric is the assembly layer; without it, codec modules may load but not attach into a usable card.

## Test/Build Signals
Config signal is `CONFIG_SND_AOA_FABRIC_LAYOUT`; build signal is `snd-aoa-fabric-layout.o`.
