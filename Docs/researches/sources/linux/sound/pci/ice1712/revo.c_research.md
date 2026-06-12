# Research: sources/linux/sound/pci/ice1712/revo.c

## Purpose

`revo.c` provides the low-level Envy24HT board support for M-Audio Revolution 7.1, Revolution 5.1, and Audiophile 192 cards. It initializes board-specific DAC/ADC chips, GPIO serial links, Revo 5.1 PT2258 volume control, Audiophile 192 AK4114 S/PDIF receiver access, and the `snd_ice1712_card_info` entries consumed by the shared ICE1724 driver.

## Important APIs/Data Structures

- `struct revo51_spec` stores optional per-card devices: PT2258 I2C device/controller and AK4114 receiver.
- `revo_i2s_mclk_changed()` pulses converter reset when the I2S master clock changes.
- `revo_set_rate_val()` and `ap192_set_rate_val()` update AKM DFS/MCLK state for 48/96/192 kHz ranges.
- `revo51_bit_ops` implements a GPIO-backed bit-banged I2C bus on Revo 5.1 GPIO clock/data lines.
- AKM descriptors (`akm_revo_front`, `akm_revo_surround`, `akm_revo51`, `akm_revo51_adc`, `akm_ap192`) describe codec type, channels, controls, and chip-select GPIO wiring.
- `ap192_ak4114_read()`/`ap192_ak4114_write()` implement the AK4114 4-wire register protocol over GPIO.
- `snd_vt1724_revo_cards[]` is the exported board registration table.

## Control Flow

The shared ICE1724 probe dispatches to `revo_init()` through the matching `snd_ice1712_card_info` entry. `revo_init()` switches on `ice->eeprom.subvendor`, sets total DAC/ADC counts, allocates `ice->akm`, initializes the right AKM codec set, optionally creates the Revo 5.1 PT2258 I2C device or Audiophile 192 AK4114 receiver, and finally raises `VT1724_REVO_MUTE` to unmute the analog path.

Mixer construction later enters `revo_add_controls()`. Revolution 7.1 builds only AKM controls. Revolution 5.1 builds AKM controls plus PT2258 controls. Audiophile 192 builds AKM controls and attaches AK4114 controls to the capture substream so S/PDIF status/reporting is visible through ALSA.

Rate-change callbacks are reached from the AKM/ICE1712 clock path. They compute the AKM DFS field from the target rate, reset the codec around the register update, and for Audiophile 192 also update GPIO pins controlling AK5385A ADC rate selection.

## Dependencies

This file depends on the ICE1712/Envy24HT core (`ice1712.h`, `envy24ht.h`), AKM codec helpers, ALSA I2C bit-bang helpers, PT2258 support, AK4114 support, GPIO save/restore/read/write helpers, `udelay()`/`mdelay()`, and ALSA control/PCM objects created by the parent driver.

## Integration Points

`snd_vt1724_revo_cards[]` is consumed by the parent ICE1724 card matcher. `ice->gpio.i2s_mclk_changed`, `ice->gpio.set_pro_rate` through AKM ops, `ice->akm`, `ice->akm_codecs`, and `ice->spec` are the main state handoff points into shared driver code. AK4114 control build binds to `ice->pcm->streams[SNDRV_PCM_STREAM_CAPTURE].substream`.

## Risks

GPIO bit assignments overlap by board variant, so selecting the wrong subvendor path can drive chip selects or I2C pins incorrectly. `revo51_i2c_init()` and `ap192_ak4114_init()` allocate `ice->spec`; failures after allocation rely on card cleanup rather than local unwind. Rate switching resets codecs and can cause pops if mute sequencing is wrong. The AK4114 path deliberately disables rate checks because this board cannot detect external rates reliably.

## Test/Build Signals

Build coverage requires the ICE1712 family, AKM helpers, PT2258, AK4114, and ALSA I2C support to compile together. Runtime signals include successful card registration for all three subvendor IDs, visible expected playback/capture controls, working PT2258 controls on Revo 5.1, S/PDIF capture status on Audiophile 192, and stable playback after switching between base, double, and quad sample rates.
