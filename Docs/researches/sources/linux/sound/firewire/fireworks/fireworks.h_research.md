# Research: sources/linux/sound/firewire/fireworks/fireworks.h

## Purpose

Defines the shared Fireworks driver data model, EFW command structures, enums, constants, and cross-file function prototypes.

## Important APIs and Data Structures

`struct snd_efw` holds ALSA/FireWire identity, locks, transaction sequence state, quirks, rates, PCM/MIDI capabilities, AM824 streams, CMP connections, metering groups, hwdep lock state, response ring buffer, and AMDTP domain. It also defines packed hardware-info and meter response layouts.

## Control Flow

The header has no runtime flow; it defines the internal contracts used by command, transaction, stream, PCM, MIDI, proc, hwdep, and core files.

## Dependencies

Depends on Linux FireWire/module headers, ALSA core/PCM/rawmidi/hwdep/info/firewire headers, and shared helpers `packets-buffer.h`, `iso-resources.h`, `amdtp-am824.h`, `cmp.h`, and `lib.h`.

## Integration Points

This header integrates EFW transaction commands with ALSA runtime state and exposes the functions that each Fireworks component calls.

## Risks

Packed structures must match firmware big-endian command layouts. Array limits for MIDI ports and physical groups are enforced elsewhere; changing them affects UAPI-sized behavior and response parsing.

## Test and Build Signals

Build signals are consistent prototypes across Fireworks objects and correct compilation of packed command structures.
