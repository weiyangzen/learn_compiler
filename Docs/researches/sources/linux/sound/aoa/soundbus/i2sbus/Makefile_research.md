# Research: sources/linux/sound/aoa/soundbus/i2sbus/Makefile

## Purpose
Builds the Apple I2S bus implementation for AOA soundbus.

## Important APIs/Data Structures
Defines `snd-aoa-i2sbus.o` from `core.o`, `pcm.o`, and `control.o` when `CONFIG_SND_AOA_SOUNDBUS_I2S` is enabled.

## Control Flow
Kbuild aggregates the I2S bus module from its core, PCM, and control pieces.

## Dependencies
Depends on I2S bus sources and the soundbus/I2S Kconfig symbol.

## Integration Points
Entered from `sound/aoa/soundbus/Makefile`; `control.o` is one listed source and cooperates with I2S core/PCM code.

## Risks
This file only selects objects; missing core/PCM pieces would leave `control.c` unusable.

## Test/Build Signals
Build output is `snd-aoa-i2sbus.o` containing `control.o`.
