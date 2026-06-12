# Research: sources/linux/sound/hda/common/beep.c

## Purpose

`beep.c` implements the optional ALSA HD-audio digital PC beep input interface and helper mixer callbacks. It exposes an input device that accepts `SND_BELL` and `SND_TONE` events, converts requested frequencies to HDA beep-control parameters, powers the codec while tones play, and lets mixer switches enable or mute beep output.

## Important APIs and Data Structures

- `struct hda_beep` tracks the codec, beep widget NID, input device, work item, physical path, tone, enabled state, registration state, power hooks, and codec-specific tone mode.
- `snd_hda_attach_beep_device()` allocates `struct hda_beep`, configures an `input_dev`, creates an ALSA device, and stores it in `codec->beep`.
- `snd_hda_detach_beep_device()` frees the ALSA beep device during teardown.
- `snd_hda_enable_beep_device()` toggles beep availability and handles power-up or shutdown side effects.
- `snd_hda_mixer_amp_switch_get_beep()` and `snd_hda_mixer_amp_switch_put_beep()` adapt ordinary HDA amp switch controls so they also enable or disable the beep device.
- `beep_standard_tone()` and `beep_linear_tone()` implement standard HDA and IDT/STAC linear tone conversions.

## Control Flow

Input events reach `snd_hda_beep_event()`, which converts bell or tone requests into a cached tone value and schedules `beep_work`. `snd_hda_generate_beep()` runs asynchronously and calls `generate_tone()` if the beep device is enabled. `generate_tone()` powers up the codec on tone start, invokes optional power hooks, writes `AC_VERB_SET_BEEP_CONTROL`, and powers down when the tone stops.

Attach flow respects the `beep` hint and `codec->beep_mode` unless the codec specifically marks `beep_just_power_on`. It creates the input device, initializes the digital converter cache for linear scale, registers through `snd_device_new()`, and relies on the snd-device callbacks to register, disconnect, and free resources.

## Dependencies

This file depends on the Linux input layer, workqueues, ALSA card device management, and HDA codec helpers from `hda_beep.h` and `hda_local.h`. It is only built when `CONFIG_SND_HDA_INPUT_BEEP` is selected by the common HDA Makefile.

## Integration Points

Vendor drivers set `spec->gen.beep_nid` or attach analog/digital beep controls; SigmaTel code also sets `linear_tone`, `keep_power_at_enable`, and creates fallback beep switches. VIA code adds beep mixer controls when a beep widget is found. Generic mixer controls call the exported beep-aware get/put callbacks through `HDA_CODEC_MUTE_BEEP` style definitions.

## Risks

Tone generation is asynchronous, so teardown must cancel pending work before freeing the input device or codec state. Power sequencing is delicate because some codecs need power held while beep is enabled, while others only need power during active tones. Incorrect amp-cap detection can expose a switch that does not map to hardware mute, and wrong tone conversion can produce silence or unexpected frequencies.

## Test and Build Signals

Build signals include `beep.o` in `snd-hda-codec.o` only with `CONFIG_SND_HDA_INPUT_BEEP=y`. Runtime signals include an input device named `HDA Digital PCBeep`, functional `SND_BELL` and `SND_TONE` events, `Beep Playback Switch` or `Volume` controls when supported, no workqueue warnings during unplug/remove, and correct codec power transitions while starting and stopping tones.
