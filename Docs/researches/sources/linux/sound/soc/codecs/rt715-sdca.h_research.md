# Research: sources/linux/sound/soc/codecs/rt715-sdca.h

## Purpose
This header defines the private state, mixer-control metadata, node IDs, vendor registers, SDCA function/entity/control IDs, channel IDs, DAI IDs, and exported initialization prototypes for the RT715 SDCA codec driver.

## Important APIs/Data Structures
`struct rt715_sdca_priv` is the central per-device state shared by the SDCA codec core and SoundWire wrapper. It stores `regmap`, `mbq_regmap`, `slave`, delayed work storage, SoundWire bus parameters, initialization flags, SDW hardware version, unmute flags, and cached kcontrol values. `struct rt715_sdca_kcontrol_private` packs a base register, element count, max value, bit shift, and invert flag for custom ALSA controls.

The public APIs are `rt715_sdca_init()` and `rt715_sdca_io_init()`. Macros define MIPI interrupt registers, legacy HD-A node IDs, vendor indices such as `RT715_SDW_INPUT_SEL` and `RT715_DFLL_VAD`, SDCA function numbers (`FUN_JACK_CODEC`, `FUN_MIC_ARRAY`, `FUN_HID`), SDCA entities/FUs, SDCA controls, channels, and the 0.375 dB gain step.

## Control Flow
The header does not execute logic, but it shapes the control flow of the paired C files. The SoundWire wrapper includes it to create regmap filters using these addresses and to call the exported init functions. The codec core uses the SDCA function/entity/control/channel constants to build `SDW_SDCA_CTL()` addresses for mixer controls, DAPM power events, and PCM sample-rate programming.

## Dependencies
It includes regmap, SoundWire, SoundWire type definitions, ASoC, workqueue, and device headers because the private state embeds kernel and ALSA types. It is tightly coupled to `rt715-sdca.c` and the SDCA SoundWire wrapper.

## Integration Points
The DAI enum exposes `RT715_AIF1` and `RT715_AIF2` for the codec DAIs and for `hw_params` routing decisions. The register and SDCA constants are used by component controls, DAPM routes, hardware initialization, interrupt-mask programming, and MBQ vendor-register access.

## Risks
Because address constants are shared across regmap access, DAPM, and user-visible controls, an incorrect macro can silently program the wrong SDCA entity. The private state contains fields such as delayed work and jack-related function IDs that are mostly unused in the RT715 SDCA core, so future edits must distinguish this capture-only implementation from RT721/RT722 style jack codecs. The header guard closing comment names `__RT715_SDCA_H__`, matching the guard.

## Test/Build Signals
Compilation is the main signal: both the codec core and SoundWire wrapper must agree on the struct layout, enum values, and prototypes. Runtime validation should exercise both AIF IDs and SDCA control addresses derived from the header, especially FU volume/mute controls and `RT715_SDW_INPUT_SEL`.
