# Research: sources/linux/include/sound/ac97_codec.h

## Purpose
This header defines the legacy ALSA AC97 codec framework interface. It combines vendor-specific register constants, codec capability flags, bus and codec state objects, mixer/build callbacks, PCM slot allocation, quirks, and register access helpers.

## Important APIs/Data Structures
Vendor register constants cover SigmaTel, Analog Devices, Cirrus, Conexant, Realtek ALC, Yamaha, C-Media, and Wolfson codecs. `struct snd_ac97_build_ops` lets codec-specific code add 3D, vendor, S/PDIF, jack, suspend, and resume behavior. `struct snd_ac97_bus_ops` abstracts low-level reset, warm reset, read, write, wait, and init operations. `struct snd_ac97_bus` tracks a card, bus clock, slot usage, PCM assignments, codecs, and proc entry. `struct snd_ac97_template` describes codec creation inputs. `struct snd_ac97` is the core codec state with IDs, capabilities, register cache, locks, vendor-specific union, power-save work, embedded device, GPIO private data, and optional channel maps. Public APIs include bus/mixer creation, register read/write/update helpers, reset, hardware tuning, rate programming, PCM assign/open/close, and double-rate PCM rules.

## Control Flow
A low-level driver creates an AC97 bus with `snd_ac97_bus()`, then instantiates a codec through `snd_ac97_mixer()` using a template. The framework resets and identifies the codec, reads capability registers, builds mixer and optional S/PDIF/vendor controls through build callbacks, caches register values, and exposes PCM slot allocation through `snd_ac97_pcm_assign()` and `snd_ac97_pcm_open()`. Runtime control paths use the update helpers to change registers safely, and PM paths call suspend/resume callbacks when enabled.

## Dependencies
The header depends on Linux bit operations, device, and workqueue support plus ALSA AC97 register, PCM, control, and info headers. It references PCI devices for quirks, `snd_pcm_chmap` for channel mapping, and `ac97_bus_type` for ad hoc device-driver access.

## Integration Points
It is the main include for legacy AC97 codec drivers and AC97-capable host drivers. It integrates with ALSA cards from `sound/core.h`, controls from `sound/control.h`, PCM runtime from `sound/pcm.h`, proc info from `sound/info.h`, and the register constants from `sound/ac97/regs.h`. Platform data can be attached to the embedded codec device through `snd_ac97_dev_add_pdata()`.

## Risks
The API mixes hardware register cache, vendor quirks, PCM slot allocation, and control construction, so ordering mistakes during probe can leave stale cached values or wrong capabilities. AC97 paging, AD18xx multi-codec handling, and independent SDIN support require the documented locks. Quirk selection by PCI IDs and codec IDs can misconfigure boards if masks are too broad. Power-save stubs return success when disabled, so callers must not assume power accounting occurred.

## Test/Build Signals
Build coverage should include AC97 host drivers, codec mixer creation, PM-enabled and PM-disabled configurations, and power-save-enabled builds. Runtime signals include successful codec ID detection, stable mixer controls, correct PCM slot allocation for front/rear/LFE/S/PDIF modes, rate-setting success for advertised capabilities, and clean suspend/resume register restoration.

