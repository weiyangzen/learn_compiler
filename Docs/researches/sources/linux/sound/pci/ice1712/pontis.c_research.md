# Research: sources/linux/sound/pci/ice1712/pontis.c

## Purpose
This file supports Pontis MS300 VT1720 boards. It initializes and controls a WM8776 codec over I2C, bitbangs a CS8416 S/PDIF receiver over GPIO SPI, exposes mixer controls for playback/capture, S/PDIF input source, channel swap and bypass, exposes debugging proc entries, and provides a full EEPROM override.

## Important APIs/data structures
- WM8776 register constants cover headphone, DAC, ADC, mux, interface, power, and reset registers.
- `PONTIS_CS_*` GPIO bits implement CS8416 chip select, clock, read data, and write data.
- `wm_get()`, `wm_put_nocache()`, and `wm_put()` use `ice->akm[0].images` as a WM8776 register cache.
- `pontis_controls[]` defines PCM playback volume, capture volume, CD/Line capture switches, analog bypass, output channel swap, IEC958 input source, and raw GPIO mask/direction/data controls.
- `snd_vt1720_pontis_cards[]` exports the board entry with dummy subdevice ID `VT1720_SUBDEVICE_PONTIS_MS300`.

## Control flow
`pontis_init()` marks the card as VT1720, sets two DACs and two ADCs, allocates AKM image storage for register caching, initializes WM8776 with two staged tables, resets CS8416 through AC97 command register bit 7, and writes CS8416 setup registers through GPIO SPI. `pontis_add_controls()` registers board controls and creates `wm_codec` and `cs_codec` proc entries. Mixer callbacks read/write the WM cache and hardware registers under `ice->gpio_mutex`. S/PDIF source selection stores the selected input in `ice->gpio.saved[0]` and writes CS8416 register `0x04`.

## Dependencies
The file depends on VT1724 I2C writes, shared GPIO helpers, ALSA control/TLV/proc APIs, and the common driver's `chip_init` and `build_controls` callbacks. It uses `ice->akm` only as a convenient register-image buffer, not as a generic AKM codec.

## Integration points
`ice1724.c` can select this table through forced model or matching dummy subvendor and then applies the provided EEPROM data. Pontis-specific GPIO controls intentionally manipulate `ice->gpio.write_mask` and `ice->gpio.direction`; CS8416 SPI temporarily overrides GPIO direction/mask and restores from those cached fields.

## Risks
Raw GPIO controls can expose board-sensitive pins, with bits 4-7 reserved for CS8416. The file uses `ice->gpio.saved[0]` as S/PDIF source state, so other code must not treat it as normal GPIO shadow state. The SPI read/write paths depend on restoring cached GPIO mask and direction correctly. Proc write access to `wm_codec` can alter codec registers directly.

## Test/build signals
Build signals include successful linkage of `snd_vt1720_pontis_cards`. Runtime signals include detection as `"Pontis MS300"`, working WM8776 mixer controls, selectable IEC958 inputs, readable `wm_codec` and `cs_codec` proc files, stable GPIO controls, and successful S/PDIF capture through the selected CS8416 input.
