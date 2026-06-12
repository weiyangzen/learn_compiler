# Research: sources/linux/sound/firewire/fireface/ff.h

## Purpose

Defines the shared Fireface driver contract, including device state, model specifications, protocol callback table, enums, constants, and cross-file prototypes.

## Important APIs and Data Structures

`struct snd_ff` is the central object with ALSA/FireWire identity, locks, selected `snd_ff_spec`, MIDI state, async handler, tx/rx streams and resources, lock event state, AMDTP domain, and optional message parser. `struct snd_ff_protocol` defines all model-specific operations.

## Control Flow

The header has no runtime flow; it establishes the callback-driven architecture used by common PCM/MIDI/stream/hwdep code and former/latter protocol implementations.

## Dependencies

Depends on Linux FireWire/module/mutex headers, ALSA core/info/rawmidi/PCM/hwdep/firewire headers, and shared FireWire `lib.h`, `amdtp-stream.h`, and `iso-resources.h`.

## Integration Points

All Fireface source files include this header. It is the ABI-like internal boundary between model-independent ALSA plumbing and model-specific register/protocol code.

## Risks

Fixed MIDI array sizes and the misspelled `SND_FF_MAXIMIM_MIDI_QUADS` constant are part of the internal contract. Any callback signature or struct field change requires coordinated edits across all Fireface files.

## Test and Build Signals

Build signals are all Fireface objects compiling with consistent prototypes and object references; runtime signals are coherent spec/protocol dispatch for every matched model.
