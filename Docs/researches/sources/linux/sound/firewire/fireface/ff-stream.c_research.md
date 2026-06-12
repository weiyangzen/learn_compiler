# Research: sources/linux/sound/firewire/fireface/ff-stream.c

## Purpose

Provides common Fireface duplex stream lifecycle management over model-specific protocol callbacks.

## Important APIs and Data Structures

Exports `snd_ff_stream_get_multiplier_mode()`, duplex init/destroy/reserve/start/stop/update functions, and stream lock helpers. State is held in `struct snd_ff`, two `amdtp_stream`s, two `fw_iso_resources`, and an `amdtp_domain`.

## Control Flow

Init creates rx/tx ISO resources and AMDTP streams. Reserve stops old state, calls protocol finish/fetch-off, frees resources, maps rate to low/mid/high mode, sets AMDTP parameters from spec channel tables, calls protocol allocation, and configures period events. Start calls protocol begin, adds both streams to the domain, starts the domain, waits ready, then enables fetching.

## Dependencies

Depends on `amdtp_ff_*`, `fw_iso_resources_*`, AMDTP domain APIs, FireWire device speed, and `struct snd_ff_protocol` callbacks.

## Integration Points

This is the central runtime layer used by Fireface PCM and indirectly by MIDI/hwdep lock handling. Protocol implementations supply device-register details while this file enforces common domain sequencing.

## Risks

Update after bus reset aborts PCM and stops the domain rather than trying transparent continuation. Start order is sensitive because devices do not transmit until receiving packets. Fetching mode must be disabled on finish/error.

## Test and Build Signals

Signals include successful duplex init at probe, reserve/start/stop through PCM, proper timeout behavior, abort on bus reset, and lock status wakeups.
