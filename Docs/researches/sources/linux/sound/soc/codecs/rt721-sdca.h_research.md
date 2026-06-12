# Research: sources/linux/sound/soc/codecs/rt721-sdca.h

## Purpose
This header defines the RT721 SDCA codec state, DMIC control metadata, vendor register indices, SDCA function/entity/control/channel IDs, sample-rate indexes, HID constants, DAI IDs, and exported init prototypes.

## Important APIs/Data Structures
`struct rt721_sdca_priv` is the shared private state for the RT721 codec core and SoundWire wrapper. It stores normal and MBQ regmaps, component/slave pointers, bus parameters, init flags, calibration and interrupt mutexes, SDCA interrupt status, delayed works, jack state, jack-detect source, and software mute mirrors for FU0F and FU1E. `struct rt721_sdca_dmic_kctrl_priv` describes multichannel DMIC controls.

The header exports `rt721_sdca_io_init()` and `rt721_sdca_init()`. Macros define NIDs for analog power, DAC, jack-detect, combo jack, class-D amp, vendor blocks, HDA/SDCA float controls, HID buffer addresses, function numbers, SDCA entities, controls, channels, and frequency indexes from 8 kHz through 768 kHz.

## Control Flow
The header does not execute code, but its constants drive nearly every address calculation in `rt721-sdca.c` and `rt721-sdca-sdw.c`. DAI enum values select SoundWire ports in `hw_params`; SDCA function/entity/control IDs form `SDW_SDCA_CTL()` addresses for regmap defaults, controls, DAPM events, interrupt reads, and sample-rate writes.

## Dependencies
It includes PM, regmap, SoundWire, ASoC, and workqueue headers because private state embeds those types. It is consumed by both the RT721 codec core and SoundWire wrapper.

## Integration Points
The SoundWire wrapper uses the private state fields for interrupt disable locking, delayed work cancellation, and regcache management. The codec core uses jack/HID constants for ALSA jack reporting and DAI IDs for machine-driver-visible links.

## Risks
The header is a single point of truth for many raw hardware addresses; incorrect constants can affect jack detection, power sequencing, audio routing, or HID button parsing. The private state's software mute fields must remain synchronized with control callbacks in the C file. The broad sample-rate macro set exceeds the rates advertised by the DAIs, so changes should keep constraints and switch cases aligned.

## Test/Build Signals
Compilation across the RT721 core and wrapper validates field/prototype consistency. Runtime validation should exercise constants indirectly through preset sequences, jack/HID reporting, DAPM entity power transitions, and all DAI port/rate paths.
