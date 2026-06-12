# Research: sources/linux/sound/firewire/oxfw/oxfw-stream.c

## Purpose
This file discovers OXFW stream formats and manages duplex streaming through AV/C format commands, CMP connections, AMDTP AM824 streams, and an AMDTP domain.

## Important APIs/Data Structures
Exports include stream init/destroy/update, reserve/start/stop, formation parse/get/discover, and stream lock helpers. Important data structures are `struct snd_oxfw_stream_formation`, format arrays in `struct snd_oxfw`, `struct cmp_connection`, and `struct amdtp_stream`.

## Control Flow
Discovery queries AV/C plug info, reads stream-format LIST entries or assumes formats from current format plus signal-format inquiry, parses AM824 compound format data, records TX/RX formats, and derives MIDI port counts. Reservation checks whether CMP connections are already used, changes stream format when needed, reserves CMP bandwidth/channel resources, and configures domain periods. Start establishes CMP connections, adds RX and optional TX streams, chooses initial skip/replay behavior from quirks, starts the domain, and waits for readiness. Stop and update tear down connections and abort PCM on bus reset.

## Dependencies
The file depends on AV/C command helpers, AV/C general helpers, CMP connection APIs, AMDTP AM824 APIs, FireWire generation/speed data, and OXFW quirks defined in `oxfw.h`.

## Integration Points
PCM and MIDI code call reserve/start/stop. Probe calls discovery and init. Proc and PCM constraints use parsed formations. Bus reset handling calls `snd_oxfw_stream_update_duplex()`.

## Risks
Device behavior is heavily quirk-driven. Assumed stream formats for devices without LIST support may be incomplete. CMP external-use checks can reject devices used by other software. Format parsing rejects unsupported AM824 element types, so mixed or unusual formats may be inaccessible.

## Test/Build Signals
No standalone tests exist. Runtime validation includes format discovery on OXFW970/971 devices, stream start with jumbo/wrong-DBS/blocking quirks, bus reset recovery, and correct MIDI port discovery.
