# Research: sources/linux/sound/isa/msnd/msnd_pinnacle_mixer.c

## Purpose
`msnd_pinnacle_mixer.c` implements ALSA mixer controls for MSND cards, primarily Pinnacle/Fiji with limited Classic handling. It exposes volume controls and a capture-source selector backed by the DSP shared-memory area and auxiliary DSP commands.

## Important APIs/Data Structures
The file defines mixer indices and masks for master, PCM, aux, monitor, synth, speaker, line, mic, recording level, gains, and digital input. Exported APIs are `snd_msndmix_new()`, `snd_msndmix_setup()`, and `snd_msndmix_force_recsrc()`. Controls are described by `snd_msnd_controls`, using custom info/get/put callbacks and `private_value` as a mixer-level array index.

## Control Flow
`snd_msndmix_new()` initializes `mixer_lock`, names the mixer, and registers controls. Volume gets read cached `left_levels`/`right_levels` from `struct snd_msnd`; puts normalize 0-100 user values into 8-bit or 16-bit hardware ranges, update SMA fields, and send auxiliary requests for analog pots. Master volume updates recalculate dependent PCM, monitor, synth, and aux values. Capture source maps ALSA enum values to analog, synth/MASS, or SPDIF, then sends the corresponding `HDEXAR_*` command through the shared DSP command helpers.

## Dependencies
The mixer depends on ALSA control APIs, Linux I/O memory accessors, `struct snd_msnd` from `msnd.h`, and Pinnacle SMA/auxiliary constants from `msnd_pinnacle.h`. It calls `snd_msnd_send_word()` and `snd_msnd_send_dsp_cmd()` exported by `msnd.c`.

## Integration Points
`msnd_pinnacle.c` calls `snd_msndmix_new()` during card attach, `snd_msndmix_setup()` after DSP firmware initialization, and `snd_msndmix_force_recsrc()` after reset/resume. Power management stores and restores capture source through this mixer layer.

## Risks
The code keeps cached volume levels in `struct snd_msnd`; if initialized to zero, `snd_msndmix_setup()` writes muted levels. `snd_msndmix_volume_put()` compares cached raw 16-bit values with 0-100 user values, so change reporting can be imprecise. Digital capture source is only valid when `F_HAVEDIGITAL` is set. Classic handling rejects mic updates but still shares much of the same control table.

## Test/Build Signals
Build coverage comes from the MSND module link. Runtime signals include ALSA controls appearing with names such as `Master Volume`, `PCM Volume`, and `Capture Source`, DSP auxiliary commands succeeding on control changes, and restored mixer state after DSP reset.
