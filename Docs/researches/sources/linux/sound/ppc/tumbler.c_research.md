# Research: sources/linux/sound/ppc/tumbler.c

## Purpose
This file implements the low-level mixer, GPIO, I2C codec setup, automute, and suspend/resume support for PowerMac Tumbler and Snapper audio hardware. It bridges the older `snd-powermac` card model to TAS3001c/TAS3004 codec registers and PowerMac device-tree GPIOs.

## Important APIs and Data Structures
- `snd_pmac_tumbler_init(struct snd_pmac *chip)` is the exported initialization entry point used by the PowerMac driver after it has identified a Tumbler or Snapper model.
- `struct pmac_tumbler` stores the Keywest I2C client wrapper, reset/mute/detect GPIO descriptors, saved mixer state, mono/mix volume state, DRC state, capture source, and automute flags.
- `struct pmac_gpio` records the firmware-derived GPIO address and polarity values used by `write_audio_gpio()`, `check_audio_gpio()`, and `read_audio_gpio()`.
- ALSA mixer controls are declared in `tumbler_mixers`, `snapper_mixers`, `tumbler_hp_sw`, `tumbler_speaker_sw`, `tumbler_lineout_sw`, and `tumbler_drc_sw`.
- Codec programming helpers include `tumbler_set_master_volume()`, `tumbler_set_drc()`, `snapper_set_drc()`, `tumbler_set_mono_volume()`, `snapper_set_mix_vol()`, and `snapper_set_capture_source()`.

## Control Flow
Initialization allocates `struct pmac_tumbler`, records cleanup and PM callbacks in `struct snd_pmac`, discovers reset/mute/detect GPIOs from Open Firmware nodes, resets the codec, discovers the TAS I2C address from `deq` or `codec`, initializes the Keywest I2C client, and registers model-specific mixer controls. Tumbler uses TAS3001c mono PCM/bass/treble controls; Snapper uses TAS3004 stereo mix controls plus capture source selection. If automute support is compiled in, headphone and line-out IRQs schedule `device_change_handler()`, which reads detect GPIOs, toggles mute GPIOs, optionally adjusts DRC, and notifies ALSA controls. Suspend saves and mutes master state, powers down or resets codec GPIOs, and disables jack IRQs; resume resets and replays all shadow mixer state to the codec.

## Dependencies
The file depends on the PowerMac ALSA core in `pmac.h`, Keywest I2C helpers, Open Firmware device tree APIs, `pmac_call_feature()` GPIO operations, `linux/i2c.h`, and ALSA control APIs. Register values are translated through the tables in `tumbler_volume.h`. Compile-time behavior is affected by `CONFIG_PM`, `PMAC_SUPPORT_AUTOMUTE`, and `CONFIG_SND_POWERMAC_AUTO_DRC`.

## Integration Points
`snd_pmac_tumbler_init()` integrates with the `snd-powermac` model selection path and stores all runtime state in `chip->mixer_data`. It registers controls on `chip->card`, hooks `chip->suspend`, `chip->resume`, `chip->detect_headphone`, and `chip->update_automute`, and uses `snd_pmac_keywest_init()` for codec access. Mixer writes ultimately become SMBus byte or block writes to TAS registers, while jack state changes are exposed through existing PowerMac automute controls.

## Risks
Device-tree parsing has several fallback and polarity heuristics, including platform-script inspection, so hardware variants can fail silently or invert mute behavior if properties are missing or unexpected. I2C writes are often best-effort after state has already been updated, which can leave software shadow state ahead of hardware. The automute work item uses static globals for `device_change` and `device_change_chip`, matching the single-device assumption but limiting robustness. Some IRQ request failures return success from init, leaving jack detection disabled without failing the whole driver.

## Test and Build Signals
Build coverage comes from PowerMac sound configurations that include the Tumbler/Snapper model support and from configurations toggling `CONFIG_PM`, automute, and auto-DRC. Runtime signals include ALSA mixer control creation, codec I2C write errors, headphone and line-out IRQ handling, suspend/resume restoration, and correct mute behavior when plugging outputs.
