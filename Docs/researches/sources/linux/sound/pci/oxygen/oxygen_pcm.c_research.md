# Research: sources/linux/sound/pci/oxygen/oxygen_pcm.c

## Purpose
This file implements ALSA PCM devices and DMA programming for Oxygen playback and capture channels, including multichannel I2S playback, S/PDIF playback/capture, analog capture, AC'97 front-panel playback, triggers, pointers, and hardware constraints.

## Important APIs/Data Structures
The public entry point is `oxygen_pcm_init()`. Important static structures are `oxygen_stereo_hardware`, `oxygen_multichannel_hardware`, `oxygen_ac97_hardware`, the per-channel hardware table, `channel_base_registers`, and six `snd_pcm_ops` tables. PCM channel IDs come from `oxygen.h`.

## Control Flow
Open selects hardware capabilities based on channel and model, applies model hardware filters, constrains periods/buffers/channels, stores the active substream, and updates S/PDIF PCM control state. `hw_params` writes DMA address/count registers and channel-specific format/rate/MCLK registers, then calls model ADC/DAC parameter callbacks. `prepare` flushes DMA and enables period interrupts as needed. `trigger` starts, stops, or pauses grouped substreams by writing DMA status/pause masks. `pointer` derives frame position from the current DMA address register. `oxygen_pcm_init()` conditionally creates ALSA PCM devices based on `device_config`.

## Dependencies
The file depends on ALSA PCM APIs, PCI DMA buffers, Oxygen register definitions, mixer update functions, and model callbacks for hardware filtering and codec parameter changes.

## Integration Points
It is called from `oxygen_pci_probe()` after card identity is known. It feeds mixer state through `oxygen_update_spdif_source()` and `oxygen_update_dac_routing()` and feeds codec state through `model.set_dac_params()` and `model.set_adc_params()`.

## Risks
The snapshot contains duplicated code in `oxygen_rate()` and `oxygen_trigger()`, which should be treated as build-review signals. DMA counters are programmed in dwords and differ for multichannel 24-bit counters; mistakes can corrupt period timing. Channel-to-register routing depends tightly on `device_config`.

## Test/Build Signals
Build signals include valid `snd_pcm_ops` initializers. Runtime signals include correct ALSA PCM device names, successful `hw_params` across supported rates/formats, stable period interrupts, and accurate playback/capture positions.
