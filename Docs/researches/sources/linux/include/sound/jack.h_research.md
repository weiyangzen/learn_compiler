# Research: sources/linux/include/sound/jack.h

## Purpose
This header defines ALSA's jack abstraction for reporting physical connector and button state through ALSA controls and optionally input devices.

## Important APIs/Data Structures
`enum snd_jack_types` defines bitmask values for headphone, microphone, headset, line/video/AV in/out, USB, and up to six buttons. `struct snd_jack` stores ALSA control linkage, card/id, optional input device state and key mapping, cached hardware status, private data, and free hook. APIs include `snd_jack_new`, `snd_jack_add_new_kctl`, `snd_jack_set_key`, and `snd_jack_report`.

## Control Flow
A driver creates a jack, optionally adds controls and input key mapping, then calls `snd_jack_report` whenever hardware detection changes. With jack support disabled, the creation/reporting APIs become stubs so callers build but no user-visible jack device is created.

## Dependencies
The header includes `sound/core.h` and forward-declares `struct input_dev`. Real functionality is gated by `CONFIG_SND_JACK` and input-device support by `CONFIG_SND_JACK_INPUT_DEV`.

## Integration Points
Codec drivers, machine drivers, USB audio, and HDA jack parsers use this interface to expose connector state to userspace mixers, desktop policy daemons, and input-event consumers for headset buttons.

## Risks
The enum must stay in sync with the lookup table in the jack core. Button bits are intentionally separate from switch bits. Drivers must report complete bitmasks or stale cached status can remain visible. Disabled stubs can hide missing jack support in minimal configs.

## Test/Build Signals
Build signals are compilation with jack and input-device options enabled and disabled. Runtime signals include ALSA jack controls, input events for buttons, correct hotplug state transitions, and no stale status after suspend/resume or unplug.
