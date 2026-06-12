# Research: sources/linux/sound/soc/au1x/ac97c.c

## Purpose
This file implements the ASoC CPU DAI driver for the older Au1000/Au1500/Au1100 AC97C controller. It provides AC97 bus operations, stereo playback/capture DAI capabilities, raw register access, DMA ID handoff, and suspend/resume handling.

## Important APIs and Data Structures
- `struct au1xpsc_audio_data` from `psc.h` holds MMIO base, config, mutex, DAI driver, PM state, and DMA IDs.
- `ac97c_bus_ops` implements AC97 codec register read, write, cold reset, and warm reset.
- `au1xac97c_dai_driver` exposes the `alchemy-ac97c` DAI with continuous-rate stereo S16 LE/BE playback and capture.
- `ac97c_workdata` is a global singleton used by AC97 bus callbacks.

## Control Flow
Probe allocates context, maps the AC97C MMIO resource, reads playback and capture DMA resources, enables the controller clock, writes base slot configuration, installs AC97 bus ops, registers the component/DAI, and finally publishes the singleton context. AC97 read/write callbacks serialize command-register access with a mutex and retry around controller-pending timeouts. Startup attaches the DMA ID array to each substream. Remove unregisters the component, disables the controller, and clears the singleton. PM suspend disables the controller; resume reenables it and restores config.

## Dependencies
The file depends on Au1x platform headers, raw MMIO access, platform DMA resources, ASoC AC97 bus infrastructure, and the legacy Au1000 DMA platform driver for actual PCM movement.

## Integration Points
Machine drivers such as DB1000 bind to CPU DAI `alchemy-ac97c` and platform `alchemy-pcm-dma.0`. The AC97 codec layer calls `ac97c_bus_ops` through `snd_soc_set_ac97_ops()`.

## Risks
The singleton `ac97c_workdata` prevents multiple independent AC97C instances. AC97 register access depends on short polling windows and a hardware erratum where read data is valid briefly. Probe registers AC97 ops before setting the singleton, so ordering assumptions matter. Raw register writes lack regmap protection and depend on barriers.

## Test and Build Signals
Build tests should enable `SND_SOC_AU1XAC97C` and AC97 codec support. Runtime checks include AC97 codec reset/read/write success, DB1000 card registration, both DMA resource IDs present, playback/capture startup, and suspend/resume restoring AC97 configuration.
