# Research: sources/linux/sound/firewire/motu/motu-stream.c

## Purpose
This file manages MOTU duplex FireWire streaming: packet-format caching, isochronous resource allocation, session register programming, AMDTP domain start/stop, parser initialization, and stream locking.

## Important APIs/Data Structures
Exports include `snd_motu_stream_init_duplex()`, `destroy_duplex()`, `cache_packet_formats()`, `reserve_duplex()`, `start_duplex()`, `stop_duplex()`, `lock_try()`, and `lock_release()`. It operates on `struct snd_motu`, `fw_iso_resources`, `amdtp_stream`, `amdtp_domain`, and the MOTU cache used by AMDTP MOTU packet handling.

## Control Flow
Reservation reads the current clock, stops any old domain/session when needed, sets the requested clock rate, refreshes packet formats, allocates TX/RX isochronous resources, configures period events, and allocates event-offset cache storage. Start checks for streaming errors and bus-generation changes, ensures hardware packet format flags, initializes the appropriate DSP parser, writes session channel registers, adds both streams to the AMDTP domain, starts the domain, waits for readiness, and enables frame fetching. Stop tears down the domain, session, resources, and event cache once all substreams are gone.

## Dependencies
The file depends on MOTU protocol helpers, MOTU transaction helpers, AMDTP domain/stream APIs, FireWire isochronous resource APIs, model flags from `motu.h`, and DSP parser initialization symbols.

## Integration Points
PCM and MIDI open/close paths reserve, start, and stop streams through these APIs. Protocol files provide packet-format and clock behavior. Transaction handling provides register I/O and notification wakeups.

## Risks
Session programming writes multiple device registers; partial failure paths stop the domain and finish the session but rely on hardware accepting cleanup writes. Resource allocation must stay synchronized with `substreams_counter`. Parser initialization is model-flag-driven and must match packet layouts.

## Test/Build Signals
No standalone tests exist. Build signals come from the MOTU module. Runtime validation includes duplex playback/capture, bus reset recovery, sample-rate switches, MIDI-enabled models, and hwdep lock-status events.
