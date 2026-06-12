# Research: sources/linux/drivers/staging/greybus/audio_helper.c

## Purpose
`audio_helper.c` provides ALSA SoC helper routines for Greybus audio. It links DAI widgets to stream-related widgets, frees dynamically added DAPM widgets and paths, and removes component controls by ID.

## Important APIs/data structures
- Exports `gbaudio_dapm_link_component_dai_widgets()`, `gbaudio_dapm_free_controls()`, and `gbaudio_remove_component_controls()`.
- Operates on `struct snd_soc_card`, `struct snd_soc_dapm_context`, `struct snd_soc_dapm_widget`, `struct snd_soc_dapm_path`, `struct snd_kcontrol_new`, and `struct snd_card`.

## Control flow
The DAI-link helper scans card widgets in a DAPM context and finds widgets whose stream names include the DAI widget stream name; the actual path-adding code is currently commented. The free path/widget helpers unlink list nodes and free allocated widget/path memory. Control removal builds `snd_ctl_elem_id` values, respecting component name prefixes, and calls `snd_ctl_remove_id()`.

## Dependencies
Depends on ALSA core, SoC, and DAPM APIs. It is declared by `audio_helper.h` and consumed by `audio_codec.c`.

## Integration points
`gbaudio_register_module()` calls the DAI-widget linking helper after dynamic topology registration. `gbaudio_unregister_module()` calls the control and DAPM free helpers to remove dynamic topology from a live SoC card.

## Risks
The DAI linking function currently logs candidate paths but does not add them because the `snd_soc_dapm_add_path()` code is commented. Manual DAPM widget/path freeing touches internal lists directly and is sensitive to ALSA core changes. Widget removal searches by name, so duplicate names could remove the wrong widget.

## Test/build signals
Runtime signals include successful dynamic module unregister without stale ALSA controls/widgets. Debug logs from DAI linking indicate discovered stream-widget relationships. Build signals are references from `gb-audio-codec.o`.
