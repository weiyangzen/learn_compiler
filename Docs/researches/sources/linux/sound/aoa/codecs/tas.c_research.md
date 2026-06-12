# Research: sources/linux/sound/aoa/codecs/tas.c

## Purpose
Implements the AOA TAS codec driver for Apple machines, including I2C register programming, ALSA mixer controls, DRC, clock switching, transfer descriptions, and power management.

## Important APIs/Data Structures
Key pieces are `struct tas`, `tas_write_reg()`, `tas_set_volume()/mixer()/bass()/treble()/drc()`, ALSA controls for volume/mute/mixer/DRC/capture/bass/treble, `tas_reset_init()`, `tas_init_codec()`, `tas_exit_codec()`, and the I2C `tas_driver`.

## Control Flow
I2C probe registers the codec with AOA. Fabric attach initializes ALSA controls and hardware state. Mixer control callbacks update cached settings and immediately write TAS registers. Clock switching mutes/halts outputs as needed, and suspend/resume reset or restore codec state.

## Dependencies
Depends on AOA core, ALSA controls/devices, I2C, soundbus codec-info APIs, TAS headers/tables, and fabric-provided GPIO reset/mute behavior.

## Integration Points
Built by `SND_AOA_TAS`; layout fabric matches TAS-capable layouts, sets connection data, and uses codec transfer information during soundbus stream setup.

## Risks
Many controls share cached state and hardware writes, so locking/ordering around mixer updates and suspend/resume matters. Gain and EQ table indexing must stay in range. Reset timing and GPIO behavior are platform-sensitive.

## Test/Build Signals
Build signal is `snd-aoa-codec-tas`. Runtime signals include I2C probe, codec attach, ALSA controls, successful reset init, stream clock switching, and restored controls after resume.
