# Research: sources/linux/sound/aoa/soundbus/Kconfig

## Purpose
Defines Apple Soundbus and I2S bus configuration for AOA.

## Important APIs/Data Structures
`SND_AOA_SOUNDBUS` selects generic soundbus support and `SND_AOA_SOUNDBUS_I2S` enables I2S bus support with a PCI dependency.

## Control Flow
Soundbus can be enabled as a tristate; I2S support is available only when soundbus and PCI are enabled.

## Dependencies
`SND_AOA_SOUNDBUS` selects `SND_PCM`; `SND_AOA_SOUNDBUS_I2S` depends on `SND_AOA_SOUNDBUS && PCI`.

## Integration Points
Feeds `sound/aoa/soundbus/Makefile` and the `i2sbus` subdirectory used by the layout fabric.

## Risks
I2S support will be absent on non-PCI builds even if AOA core/codecs are present.

## Test/Build Signals
Config signals are `CONFIG_SND_AOA_SOUNDBUS` and `CONFIG_SND_AOA_SOUNDBUS_I2S`; build outputs follow in Makefiles.
