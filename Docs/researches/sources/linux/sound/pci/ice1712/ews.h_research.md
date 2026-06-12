# Research: sources/linux/sound/pci/ice1712/ews.h

## Purpose
`ews.h` defines Terratec/terrasoniq ICE1712 board identifiers, device-description strings, exported card table declaration, GPIO bit assignments, and I2C addresses used by `ews.c`.

## Important APIs/Data Structures
- `EWS_DEVICE_DESC` lists supported EWX, EWS88, DMX 6Fire, Phase 88, and TS88 devices.
- `ICE1712_SUBDEVICE_*` constants identify each supported board/revision.
- `extern struct snd_ice1712_card_info snd_ice1712_ews_cards[];` exposes the card-info table to the core driver.
- GPIO definitions describe shared serial clock/data/RW pins, EWX sensitivity pins, EWS88 CS8414 rate pins, MIDI pins, and DMX 6Fire chip-select pins.
- I2C address macros define CS8404, PCF8574, PCF8575, PCF9554, and CS8427 addresses.

## Control Flow
The header contains no executable logic. Its IDs select branches in `snd_ice1712_ews_init` and `snd_ice1712_ews_add_controls`, and its bit masks drive GPIO line manipulation in I2C, AKM chip selection, and mixer-control callbacks.

## Dependencies
- Requires `struct snd_ice1712_card_info` from `ice1712.h` at inclusion sites.
- Depends on the ICE1712 GPIO model where an 8-bit indirect GPIO register is used for serial, RW, chip-select, and MIDI-related control lines.
- The I2C address values must match the external board modules expected by `ews.c`.

## Integration Points
- Included by `ews.c` for all Terratec-specific dispatch and GPIO work.
- Included by `ice1712.c` so the EWS card table participates in probe-time matching.
- Address macros feed `snd_i2c_device_create` and CS8427 initialization.

## Risks
- EWX, EWS88, and DMX 6Fire reuse the same bit positions for different functions; code must always branch by subvendor before applying masks.
- Address macros use shifted 7-bit forms for some PCF/CS8404 devices but a literal CS8427 address for 6Fire, so callers must know the address convention expected by the ALSA helper.
- The TS88 model reuses the `phase88` model string in the card table, so model-option matching can intentionally map to shared initialization.

## Test/Build Signals
- Compile-time signal is clean inclusion by `ews.c` and `ice1712.c`.
- Probe-time signal is matching EEPROM subvendor IDs to the expected entries in `snd_ice1712_ews_cards[]`.
- Runtime signal is correct card-specific control exposure and successful I2C access to the devices at the defined addresses.
