# Research: sources/linux/sound/pci/ca0106/ca0106_mixer.c

## Purpose

`ca0106_mixer.c` implements ALSA mixer/control support for the CA0106 driver. It exposes playback volumes, SPDIF controls, digital and analog capture source controls, I2C ADC capture volumes, GPIO-based shared jack controls, optional SPI DAC mute controls, virtual master controls, and mixer suspend/resume save/restore.

## Important APIs/Data Structures

- Routing helpers include `ca0106_spdif_enable()`, `ca0106_set_capture_source()`, `ca0106_set_i2c_capture_source()`, `ca0106_set_capture_mic_line_in()`, and `ca0106_set_spdif_bits()`.
- Control callbacks implement get/put/info for SPDIF enable, digital capture source, I2C analog capture source, shared mic/line or line/side jack selection, IEC958 status, CA0106 playback/capture volumes, I2C ADC capture volumes, and SPI DAC mute bits.
- `snd_ca0106_volume_ctls` defines analog/IEC958 playback volume controls, capture feedback volume, IEC958 mask/default/stream controls, SPDIF playback switch, and capture source enums.
- `snd_ca0106_volume_i2c_adc_ctls` adds per-source phone/mic/line/aux capture volume controls for I2C ADC cards.
- `snd_ca0106_volume_spi_dac_ctl()` creates per-channel analog playback switches from the card-detail SPI DAC nibble mapping.
- `remove_ctl()` and `rename_ctl()` reshape AC97-created controls into CA0106-specific capture naming.
- `snd_ca0106_mixer()` is the exported mixer setup entry point.
- Under PM sleep, `saved_volumes`, `snd_ca0106_mixer_suspend()`, and `snd_ca0106_mixer_resume()` preserve volume and routing state.

## Control Flow

Mixer creation starts in `snd_ca0106_mixer()`. It removes AC97 controls that do not apply, renames selected AC97 playback controls as AC97 capture controls, adds the base CA0106 volume/SPDIF/capture controls, then conditionally adds I2C ADC controls and the correct shared-jack selector based on `details->gpio_type`. For SPI DAC cards it dynamically creates analog playback mute switches for each mapped channel. It then creates a virtual master playback volume and, on SPI DAC cards, a virtual master playback switch with followers.

Control put callbacks update cached fields in `struct snd_ca0106`, then write the relevant CA0106 indexed registers, direct GPIO register, I2C ADC registers, or SPI DAC register. IEC958 default and stream controls encode four status bytes into the driver SPDIF bit arrays and write `SPCS0` through `SPCS3`. I2C capture source changes mute the ADC input, restore the cached per-source left/right attenuation, then select the requested ADC mux source.

Suspend saves selected hardware volume registers. Resume restores them, reapplies SPDIF routing, digital and analog capture source, SPDIF bits, and shared-jack GPIO state for I2C ADC cards.

## Dependencies

This file depends on ALSA control, TLV, PCM, AC97, and info APIs; Linux I/O and delay/moduleparam headers; and CA0106 shared structures, register constants, and pointer/I2C/SPI helpers from `ca0106.h` and `ca0106_main.c`.

## Integration Points

- Called from `ca0106_main.c` after optional AC97 mixer creation, so it can remove and rename AC97 controls.
- Uses `struct snd_ca0106_details` selected during PCI probe to decide which controls are valid for the specific card.
- Writes hardware through `snd_ca0106_ptr_write()`, `snd_ca0106_i2c_write()`, `snd_ca0106_spi_write()`, and direct `CA0106_GPIO` I/O.
- PM callbacks are called by `ca0106_main.c` suspend/resume when `CONFIG_PM_SLEEP` is enabled.

## Risks

The mixer has several hardware-variant paths controlled by card details; incorrect details can expose GPIO, I2C, or SPI controls for absent hardware. IEC958 default writes intentionally mirror into stream bits for compatibility and the comment marks this as not safe. I2C source switching temporarily mutes and rewrites ADC attenuation, so cache correctness matters. SPI mute controls interpret a packed DAC mapping and directly manipulate cached SPI register images. Removing and renaming AC97 controls depends on exact control names produced by the AC97 layer.

## Test/Build Signals

Build signals include successful compilation with and without `CONFIG_PM_SLEEP` and with the CA0106 composite object. Runtime signals include the expected mixer name `CA0106`, presence of base volume/SPDIF controls, I2C ADC controls only on matching cards, SPI analog mute switches only on SPI DAC cards, virtual master controls following child controls, SPDIF switching changing route/GPIO state, capture source changes updating ADC or CA0106 registers, and suspend/resume preserving volume and routing.
