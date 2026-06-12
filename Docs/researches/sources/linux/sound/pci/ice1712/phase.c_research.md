# Research: sources/linux/sound/pci/ice1712/phase.c

## Purpose
This file implements Terratec PHASE 22, Terratec PHASE 28, and Terrasoniq TS22 PCI support. PHASE 22/TS22 use an AK4524 through generic AKM helpers; PHASE 28 uses a WM8770 codec over GPIO-bitbanged SPI with custom mixer controls for eight-channel playback, master and PCM attenuation, mutes, deemphasis, and ADC oversampling.

## Important APIs/data structures
- `struct phase28_spec` stores cached master and per-DAC volume/mute state.
- WM8770 register constants define DAC attenuation, digital attenuation, mute, interface, master, ADC, mux, output mux, and reset registers.
- `wm_vol[]` maps linear ALSA volume values to logarithmic WM8770 attenuation values.
- `akm_phase22` and `akm_phase22_priv` describe the AK4524 configuration for PHASE 22 and TS22.
- `phase28_dac_controls[]` and `wm_controls[]` define PHASE 28 mixer controls.
- `snd_vt1724_phase_cards[]` exports all three board registrations.

## Control flow
`phase22_init()` configures channel counts, marks VT1720-style 16-bit GPIO for HT-S hardware, allocates one AKM codec, and initializes it. `phase22_add_controls()` delegates to generic AKM control creation. `phase28_init()` allocates `phase28_spec` and AKM image storage, configures GPIO direction, resets the WM codec, writes an initialization table over SPI, initializes cached master and per-channel volumes to mute, and writes effective attenuation. Control callbacks update cached software state and then call `wm_set_vol()` to combine per-channel and master mute/volume into codec register writes. `phase28_add_controls()` registers all PHASE 28 controls.

## Dependencies
The implementation depends on common GPIO helpers, `PHASE28_*` GPIO definitions from `phase.h`, ALSA TLV/control helpers, and generic AKM helper functions for PHASE 22/TS22. It uses save/restore GPIO helpers around SPI sequences that temporarily repurpose GPIO pins.

## Integration points
The common driver matches subvendor IDs to the appropriate `snd_ice1712_card_info` entry. PHASE 22/TS22 expose generic AKM controls; PHASE 28 exposes custom WM8770 controls. EEPROM override arrays supply all base VT1724 configuration to `ice1724.c`.

## Risks
The PHASE 28 SPI path relies on exact GPIO masks, delays, and save/restore ordering. Several controls maintain software volume/mute caches rather than reading hardware back. PHASE 22 comments note CS8416 support is unknown for some revisions, so digital receiver behavior may vary by hardware. Volume combination logic is easy to regress because master and per-channel mute bits both influence the final attenuation register.

## Test/build signals
Build signals include successful registration of `snd_vt1724_phase_cards` and use of AKM helper symbols. Runtime signals include PHASE 22/TS22 generic AK4524 controls, PHASE 28 eight-output mixer controls, working master/per-channel mutes, valid EEPROM override selection, and no GPIO corruption after SPI-based WM8770 register writes.
