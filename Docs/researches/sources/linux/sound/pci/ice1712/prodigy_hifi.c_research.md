# Research: sources/linux/sound/pci/ice1712/prodigy_hifi.c

## Purpose
This file supports Audiotrak Prodigy 7.1 HiFi, Audiotrak Prodigy HD2, and Hercules Fortissimo IV boards. It manages WM8776 and WM8766 codecs for multichannel HiFi/Fortissimo boards, AK4396 for HD2, custom volume/mute/capture controls, GPIO-bitbanged SPI, proc codec access, PM resume restoration, and EEPROM override tables.

## Important APIs/data structures
- `struct prodigy_hifi_spec` caches stereo master volume and up to eight per-channel volume/mute values.
- WM8776, WM8766, and AK4396 register/GPIO constants define the codec access surfaces.
- `wm_get()`, `wm_put()`, and `wm_put_nocache()` use `ice->akm[0].images` as a WM8776 register cache.
- `wm8766_spi_write()` and `ak4396_write()` implement write-only GPIO serial protocols.
- `prodigy_hifi_controls[]` defines master, front/rear/center/LFE/side playback volumes, capture controls, bypass, swap, and analog capture source.
- `prodigy_hd2_controls[]` exposes AK4396 front playback volume.
- `snd_vt1724_prodigy_hifi_cards[]` registers all three supported board variants.

## Control flow
`prodigy_hifi_init()` sets eight DACs and one ADC, allocates cache/spec state, initializes WM8776 in two phases, initializes WM8766, and installs PM resume support. Control writes combine per-output and master volume in `wm_set_vol()` or `wm8766_set_vol()` before updating codecs. `prodigy_hd2_init()` sets up a smaller AK4396-only path with one stereo DAC and one ADC. Add-control functions register the relevant control list and create a writable `wm_codec` proc node. PM resume routines reinitialize codecs and restore cached volume values.

## Dependencies
The file depends on common I2C and GPIO helpers from the VT1724 core, ALSA control/TLV/proc APIs, and board IDs from `prodigy_hifi.h`. It reuses `struct snd_akm4xxx` image memory as a codec register cache despite not using a standard AKM codec flow for WM8776/WM8766.

## Integration points
The common driver selects the specific entry based on subdevice or forced model. `chip_init` chooses the codec family and channel counts, `build_controls` installs the correct mixer surface, and optional PM hooks restore state after common chip reinitialization.

## Risks
Several codecs are write-only from the driver perspective, so cached state is authoritative. Volume paths combine master and per-channel values, making off-by-index errors audible across multiple outputs. `wm_adc_mux_put()` returns `0` even when it changes hardware, which can underreport control changes. The same initialization path is shared by Prodigy HiFi and Fortissimo IV despite different S/PDIF EEPROM settings, so changes must account for both.

## Test/build signals
Build signals include successful registration of all three card entries. Runtime signals include the right model/driver string, working multichannel playback volumes for Prodigy HiFi/Fortissimo, AK4396 volume control on HD2, readable/writable `wm_codec` proc state where applicable, and restored mixer volumes after suspend/resume.
