# Research: sources/linux/sound/firewire/amdtp-am824.h

## Purpose

`amdtp-am824.h` declares the public AM824 protocol helpers used by FireWire ALSA drivers that transport PCM and MIDI over IEC 61883-6 AMDTP streams.

## Important APIs and Data Structures

- `AM824_IN_PCM_FORMAT_BITS` and `AM824_OUT_PCM_FORMAT_BITS` advertise S32 PCM formats.
- `AM824_MAX_CHANNELS_FOR_PCM` caps PCM channels at 64 per stream.
- `AM824_MAX_CHANNELS_FOR_MIDI` caps MIDI conformant data channels at one, which represents up to eight MPX-MIDI streams.
- Declared functions configure stream parameters, PCM/MIDI positions, PCM hardware constraints, MIDI triggering, and AM824 stream initialization.

## Control Flow

Callers initialize an `amdtp_stream` for AM824 with `amdtp_am824_init()`, set stream parameters before start, optionally remap PCM or MIDI data-channel positions, add PCM constraints during ALSA hardware setup, and call `amdtp_am824_midi_trigger()` from raw MIDI trigger callbacks to attach or detach active MIDI substreams.

## Dependencies

The header depends on ALSA PCM/rawmidi types and the generic `amdtp-stream.h` definitions for `struct amdtp_stream`, stream direction, and protocol flags.

## Integration Points

This header is the interface between family-specific FireWire drivers and the AM824 implementation. It allows device drivers to use the common AMDTP stream engine without knowing the private `struct amdtp_am824` layout.

## Risks

The fixed format macros expose only S32 formats even though AM824 carries 24 meaningful bits, so callers must also apply the helper constraints. The MIDI maximum models one MIDI conformant data channel; devices with unusual layouts need careful position mapping or another protocol layer.

## Test and Build Signals

Build signals include family drivers compiling against these declarations and `amdtp-am824.c` exporting matching symbols. Runtime signals include devices advertising S32 PCM, correct channel-count rejection at limits, functional position remapping, and MIDI trigger callbacks activating the intended port.
