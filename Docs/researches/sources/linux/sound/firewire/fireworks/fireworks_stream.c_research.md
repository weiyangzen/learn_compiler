# Research: sources/linux/sound/firewire/fireworks/fireworks_stream.c

## Purpose

Manages Fireworks duplex isochronous streaming using CMP plug connections and AM824 streams.

## Important APIs and Data Structures

Important functions are `snd_efw_stream_init_duplex()`, `snd_efw_stream_reserve_duplex()`, `snd_efw_stream_start_duplex()`, `snd_efw_stream_stop_duplex()`, `snd_efw_stream_update_duplex()`, destroy, and lock helpers. Local helpers initialize streams, reserve CMP resources, start connections, and check external connection use.

## Control Flow

Init creates CMP output/input connections, initializes tx/rx AM824 streams with Fireworks quirks, initializes the AMDTP domain, and sets IEC61883 transport mode. Reserve checks for external CMP users, changes sample rate if needed, reserves CMP bandwidth for both streams, and sets period events. Start establishes CMP connections, adds streams, starts the domain, and waits up to one second.

## Dependencies

Depends on CMP helpers, AM824 stream helpers, AMDTP domain APIs, Fireworks command helpers, and firmware quirk flags from probe.

## Integration Points

This is the central runtime engine for Fireworks PCM and MIDI. It uses CMP instead of raw `fw_iso_resources`, so plug control and connection ownership are part of stream setup.

## Risks

Several firmware quirks alter DBC/DBS behavior. Connections already established by other software cause `-EBUSY`. Error paths must break and release both CMP connections consistently.

## Test and Build Signals

Signals include IEC61883 mode set at init, successful CMP reserve/establish/break/release, streaming readiness before timeout, AudioFire quirk behavior, and PCM abort on bus reset.
