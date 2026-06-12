# Research: sources/linux/sound/soc/codecs/rt722-sdca-sdw.h

## Purpose
This header provides the RT722 SDCA regmap default table used by the SoundWire wrapper's combined MBQ-aware regmap. Defaults cover low SoundWire-visible registers, vendor/index registers, SDCA power/mute/sample-rate controls, and volume/gain state.

## Important APIs/Data Structures
The only data object is `static const struct reg_default rt722_sdca_reg_defaults[]`. It includes defaults for 0x2fxx SoundWire/SDCA registers, vendor-index-style addresses such as `0x200003c`, `0x5810000`, and `0x61000xx`, and `SDW_SDCA_CTL()` addresses for jack codec, mic array, and amp functions.

Defaults initialize FU mute/volume, PDE request-power state, clock selector sample-frequency indexes, platform gain, DMIC gain, and amp output controls. The table is consumed by `rt722_sdca_regmap` in `rt722-sdca-sdw.c`.

## Control Flow
The header itself has no control flow. Regcache uses the default table before hardware attach, while suspended, and during resume synchronization. The codec core's get paths and DAPM defaults depend on the cached state being meaningful.

## Dependencies
It depends on regmap and SoundWire register definitions, with SDCA function/entity/control/channel macros supplied by `rt722-sdca.h` before inclusion in the bus wrapper.

## Integration Points
The default table integrates with `rt722_sdca_mbq_size()`: entries must be readable and classified with the correct byte width. It also aligns with controls and DAPM widgets in `rt722-sdca.c` for headphone, headset mic, DMIC, speaker amp, and platform gain paths.

## Risks
Because RT722 uses one combined 16-bit-value regmap, default values for 1-byte SDCA controls and 2-byte MBQ registers share the same table; width mismatches can produce misleading cached values. Incorrect mute or power defaults can keep paths off until an explicit user control or DAPM event rewrites them. New controls require updates to both this defaults table and the MBQ size/readable table.

## Test/Build Signals
Compilation validates macro availability. Runtime checks should compare initial ALSA control values with hardware state, verify cached mutes and PDE power states after suspend/resume, and test representative 1-byte and 2-byte defaulted addresses through regmap readback.
