# Research: sources/linux/sound/pci/ice1712/prodigy192.c

## Purpose
This file implements AudioTrak Prodigy 192 support. It initializes a STAC9460 codec over I2C, provides DAC/ADC volume and mute controls, tracks codec rate mode changes, optionally detects and initializes an MI/ODI/O AK4114 S/PDIF input add-on over bitbanged 4-wire GPIO, and supplies EEPROM override data.

## Important APIs/data structures
- `struct prodigy192_spec` stores the optional AK4114 handle and a `mute_mutex` used around rate-change muting.
- `stac9460_put()` and `stac9460_get()` access STAC9460 registers at `PRODIGY192_STAC9460_ADDR`.
- `stac_controls[]` defines master and per-DAC playback switch/volume, ADC capture switch/volume, and analog capture input selection.
- `prodigy192_4wire_start()`, `write_data()`, `read_data()`, and `prodigy192_4wire_finish()` implement AK4114 4-wire access through GPIO pins declared in the header.
- `ak4114_controls[]` exposes MI/ODI/O IEC958 capture input selection.
- `snd_vt1724_prodigy192_cards[]` exports the board registration.

## Control flow
`prodigy192_init()` sets DAC/ADC counts, allocates board state, initializes the STAC9460 reset and master clocking registers, installs `stac9460_set_rate_val()` as the board rate hook, probes the optional MI/ODI/O card by writing and reading a safe AK4114 register, and creates AK4114 state if present. `stac9460_set_rate_val()` mutes all DAC registers, changes the master clocking mode according to rate range, then restores only channels that were unmuted. `prodigy192_add_controls()` registers STAC controls, optional AK4114 controls and build hooks, and a proc register dump.

## Dependencies
The file depends on the common VT1724 I2C helper, shared GPIO save/restore and GPIO read/write helpers, `stac946x.h` register definitions, AK4114 ALSA helpers, and ALSA control/TLV/proc APIs. It relies on `ice1724.c` to construct `ice->pcm` before AK4114 capture controls are built.

## Integration points
The board table is included by `ice1724.c`. The common rate path calls `ice->gpio.set_pro_rate`, which this file sets to `stac9460_set_rate_val()`. Optional AK4114 support integrates with the common S/PDIF capture PCM by building AK4114 controls on `ice->pcm->streams[CAPTURE].substream`.

## Risks
`stac9460_adc_mute_put()` and `stac9460_adc_vol_put()` return the last channel's change state rather than accumulating all channel changes, which can underreport ALSA control changes. Optional add-on detection writes a test byte to AK4114 state and assumes reliable round-trip communication. Rate changes require careful locking against manual mute controls. GPIO 4-wire access must restore GPIO state after every transaction.

## Test/build signals
Build signals include successful linkage with STAC946x and AK4114 helpers. Runtime signals include detection as `"Audiotrak Prodigy 192"`, visible STAC mixer controls, correct master clock switching at <=48 kHz, <=96 kHz, and >96 kHz, optional MI/ODI/O input selector when hardware is present, and readable `stac9460_codec` proc output.
