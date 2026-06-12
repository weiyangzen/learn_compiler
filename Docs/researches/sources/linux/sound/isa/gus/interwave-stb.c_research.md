# Research: sources/linux/sound/isa/gus/interwave-stb.c

## Purpose

`interwave-stb.c` is a wrapper that builds the InterWave driver in STB SoundRage32 mode. It defines `SNDRV_STB` and includes `interwave.c`, enabling TEA6330T tone-control and STB-specific PnP/module behavior.

## Important APIs/Data Structures

- `SNDRV_STB` selects STB-specific code paths in `interwave.c`.
- Including `interwave.c` generates a full module variant with STB module description and driver names.
- STB-specific structures in the included body add I2C bus/resource fields and optional PnP tone-control device handling.

## Control Flow

The file has no functions of its own. At compile time it enables `#ifdef SNDRV_STB` sections in `interwave.c`, causing the module to detect an additional TEA6330T tone-control path, request an I2C/tone-control port, rename master controls, and restore TEA6330T mixer state on resume.

## Dependencies

- Depends entirely on `interwave.c` and the `SNDRV_STB` conditional contract.
- STB mode adds dependency on ALSA TEA6330T and I2C bit-bang helpers included by `interwave.c`.
- Built as `snd-interwave-stb.o` by the GUS Makefile.

## Integration Points

- Produces a separate module from the normal InterWave driver even though both share source text.
- PnP matching in the included body expects both audio and tone-control devices for STB with TEA6330T.
- Mixer integration uses `snd_tea6330t_update_mixer()` and resume restoration paths.

## Risks

- Because it textually includes `interwave.c`, any source change must compile under both normal and `SNDRV_STB` modes.
- Accidentally building both `interwave-stb.o` and `interwave.o` into the same module would duplicate symbols.
- Missing TEA6330T support or tone-control resources causes STB detection to fail even if the InterWave audio device is present.

## Test/Build Signals

- Build `CONFIG_SND_INTERWAVE_STB`.
- Probe should use STB driver names and detect the TEA6330T tone-control bus.
- Mixer tests should confirm additional master controls and TEA6330T state restoration after resume.
