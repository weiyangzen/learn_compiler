# Research: sources/linux/sound/pci/ice1712/wtm.c

## Purpose

`wtm.c` implements Envy24HT low-level support for the ESI/EGO SYS Waveterminal 192M. It configures two STAC9460-family codecs over I2C, exposes DAC/ADC volume and mute controls, implements MIC/Line selection, handles safe rate changes, and registers the board with synthetic EEPROM data.

## Important APIs/Data Structures

- `struct wtm_spec` contains `mute_mutex`, used to serialize rate-change muting against mixer mute changes.
- `stac9460_put/get()` and `stac9460_2_put/get()` access the two codecs at `STAC9460_I2C_ADDR` and `STAC9460_2_I2C_ADDR`.
- DAC/ADC mixer callbacks implement master/channel mute, attenuation, ADC gain, ADC mute, and MIC/Line enum controls.
- `stac9460_dac_mute_all()` mutes/unmutes selected DACs across both codecs and returns a change mask.
- `stac9460_set_rate_val()` updates the master clocking register for base, mid, and high sample-rate ranges while preserving prior mute state.
- `stac9640_controls[]` declares the ALSA mixer controls; `wtm_add_controls()` registers them.
- `wtm_init()` and `snd_vt1724_wtm_cards[]` are the board entry points.

## Control Flow

The parent ICE1724 driver calls `wtm_init()` for the WTM subvendor. It sets eight DACs, four ADCs, forces RDMA1, allocates `wtm_spec`, initializes the mutex, resets/configures both STAC codecs, and installs `stac9460_set_rate_val()` as the rate callback. Control building iterates `stac9640_controls[]`.

Mixer get/put callbacks compute a target register based on control index and codec split: the first codec covers six DAC channels and one ADC pair, while the second covers the remaining DAC/ADC channels. Rate changes lock the mute mutex, mute all currently unmuted DACs, update `STAC946X_MASTER_CLOCKING` on both codecs, delay briefly, and restore only the DAC mute states that changed.

## Dependencies

The file depends on ICE1712/Envy24HT core I2C helpers, ALSA control/TLV APIs, Linux mutex/delay/slab support, board IDs from `wtm.h`, and STAC register addresses from `stac946x.h`.

## Integration Points

`snd_vt1724_wtm_cards[]` plugs the board into the ICE1724 registry with EEPROM data. `ice->spec` carries the mutex state. `ice->gpio.set_pro_rate` connects codec clocking to the common rate-change path. ALSA controls operate directly on codec registers rather than through a shared codec cache.

## Risks

The code reads hardware registers for control state, so I2C read failures would directly affect mixer values. Several get/put paths preserve bits manually; mistakes can corrupt mute or gain fields. The change-mask logic in `stac9460_dac_mute_all()` is subtle and is central to safe rate switching. Control names use `stac9640_controls` despite STAC9460 comments, which can confuse maintenance.

## Test/Build Signals

Build signals include successful compilation with STAC constants and ICE1724 I2C helpers. Runtime signals include eight DAC controls, two ADC controls, MIC/Line enums, correct mute preservation across rate changes, successful WTM subvendor registration, and stable playback/capture at base, double, and quad rates.
