# Research: sources/linux/sound/usb/card.c

## Purpose
Implements the generic ALSA USB Audio driver root: module parameters, USB probe/disconnect, ALSA card creation, stream/mixer/MIDI enumeration, power management, platform offload hooks, and device naming.

## Important APIs/data structures
Defines exported platform APIs (`snd_usb_register_platform_ops`, rediscovery, shutdown/autopm helpers), module parameters, global `usb_chip[]`, `usb_audio_driver`, USB ID table, device-name presets, and ALSA/USB card setup helpers.

## Control flow
Probe applies quirk aliases and boot quirks, reuses or creates a `snd_usb_audio` chip, parses normal or quirked interfaces, creates streams and mixer, registers the card at the last/delayed interface, stores interface data, and calls platform connect callbacks. Disconnect coordinates shutdown, waits for active users, disconnects card, releases PCM endpoints, MIDI, media, and mixers, then frees the card after the last interface. Suspend/resume forwards state to PCM, endpoints, MIDI, mixers, and platform hooks.

## Dependencies
Depends on ALSA core/control/PCM/info, Linux USB/audio descriptors/module params, and many local USB audio helpers: MIDI, MIDI2, mixer, quirks, endpoints, helper, PCM, format, power, stream, and media.

## Integration points
This is the generic driver entry point built by `sound/usb/Makefile`. Other USB audio files provide parser, endpoint, mixer, MIDI, and quirk behavior. Platform drivers can register callbacks for offload integration.

## Risks
Multi-interface device lifetime is complex: one card spans several USB interfaces and probe/disconnect can run repeatedly. Quirk alias/flags/delayed registration alter normal flow. Autopm and shutdown counters must balance to avoid use-after-disconnect or suspend leaks.

## Test/build signals
Signals include `snd-usb-audio` module build, binding to USB audio control interfaces, correct ALSA card registration after all interfaces, working suspend/resume/autosuspend, and clean teardown across PCM/MIDI/mixer resources.
