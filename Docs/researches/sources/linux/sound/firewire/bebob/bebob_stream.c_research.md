# Research: sources/linux/sound/firewire/bebob/bebob_stream.c

## Purpose
This file implements BeBoB stream discovery, clock/rate control, CMP resource management, AMDTP domain startup, channel mapping, and stream lock notifications.

## Important APIs/Data Structures
`snd_bebob_rate_table` maps seven supported rates to formation slots. Formation arrays record PCM/MIDI counts. `bridgeco_freq_table` translates BridgeCo stream-format frequency codes. The code manages `tx_stream`, `rx_stream`, `out_conn`, `in_conn`, and `domain`.

## Control Flow
Discovery queries AV/C plug info, reads stream-format entries, parses AM824 compound formations, detects MIDI external plugs, and locates the MSU sync input. Reservation checks for foreign CMP users, sets the sample rate, configures AM824 parameters, reserves both CMP connections, and sets domain period sizes. Startup maps channels, establishes both CMP connections, adds streams to the domain, starts the domain, applies M-Audio special rate confirmation when needed, and waits for readiness.

## Dependencies
The file depends on BridgeCo AV/C commands, general AV/C signal-format commands, AM824 AMDTP helpers, CMP connection helpers, FireWire ISO resources, and BeBoB model specs.

## Integration Points
PCM and MIDI callbacks call this lifecycle. Vendor specs provide clock/rate callbacks. `bebob.c` calls discovery and duplex initialization during probe.

## Risks
Both input and output CMP connections are required even for paths that appear unidirectional. Incorrect channel-position parsing can break PCM/MIDI routing. Devices may delay packet transmission, report odd MIDI counts, or start with discontinuous DBC values.

## Test/Build Signals
Runtime signals include successful formation discovery, no external CMP conflict, resources allocated for both directions, domain readiness before timeout, and lock status notifications on stream use.
