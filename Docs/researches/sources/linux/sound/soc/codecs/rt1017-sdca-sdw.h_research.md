# Research: sources/linux/sound/soc/codecs/rt1017-sdca-sdw.h

## Purpose

`rt1017-sdca-sdw.h` defines the RT1017 SoundWire SDCA driver's entity IDs, control IDs, vendor registers, stream indices, and private state structure.

## Important APIs and Data Structures

The header lists SDCA entity constants such as PDE, converter, SAPU, XU, FU, and UDMPU entities; SDCA control selectors for frequency index, requested power state, function mute/gain, SAPU protection mode, and UDMPU cluster; and vendor register addresses for RT1017-specific initialization. It defines SoundWire stream direction/index constants used by the DAI ops.

`struct rt1017_sdca_priv` stores `struct sdw_slave *`, `struct regmap *`, `struct snd_soc_component *`, initialization flags, first hardware init tracking, and stream runtime pointers for capture/playback paths.

## Control Flow

The header has no executable flow. Its entity and control IDs are used by `rt1017-sdca-sdw.c` to address SDCA controls during hardware initialization, PCM sample-rate setup, mute/volume control, power-state programming, and SoundWire stream management.

## Dependencies

This header is private to the RT1017 SDCA SoundWire driver and depends conceptually on SoundWire, regmap, and ASoC types included by the C file. It uses SDCA addressing conventions instead of a linear I2C register map.

## Integration Points

The integration point is `rt1017-sdca-sdw.c`; machine drivers do not normally include this header directly. SoundWire stream handling, DAI setup, and SDCA control writes all rely on these constants to reach the correct entities and controls.

## Risks

SDCA entity/control constants are hardware-contract values; incorrect IDs can silently target the wrong function unit or power domain. Stream-index constants must remain aligned with the DAI driver's playback/capture ordering. Private initialization flags must match the C file's SoundWire attach and PM sequencing.

## Test and Build Signals

Build signals are successful compilation of the RT1017 SDCA driver with SoundWire enabled. Runtime validation includes correct SDCA control addressing during hardware init, PCM rate programming, stream attach/detach, mute/gain changes, and power-state transitions.
