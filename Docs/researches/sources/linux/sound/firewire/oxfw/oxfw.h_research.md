# Research: sources/linux/sound/firewire/oxfw/oxfw.h

## Purpose
This header defines shared state, quirks, constants, and function declarations for the OXFW FireWire ALSA driver.

## Important APIs/Data Structures
Important declarations include `enum snd_oxfw_quirk`, `struct snd_oxfw`, `struct snd_oxfw_stream_formation`, AV/C stream command prototypes, stream lifecycle prototypes, PCM/proc/MIDI/hwdep creation functions, and special speaker/SCS.1x helpers.

## Control Flow
The header itself has little executable control flow, but it provides inline wrappers for `avc_stream_get_format_single()` and `avc_stream_get_format_list()` that select the proper entry-id argument for the common get-format function.

## Dependencies
It includes Linux device/FireWire/module/mutex/slab/compat/signal headers, ALSA control/core/PCM/info/rawmidi/firewire/hwdep headers, and local FireWire library, FCP, packet-buffer, isochronous resource, AM824, and CMP headers.

## Integration Points
All OXFW source files include this header. It binds the AV/C command layer, stream layer, PCM/MIDI/hwdep user interfaces, device quirks, and special per-device helpers into a single driver contract.

## Risks
`struct snd_oxfw` contains shared mutable state for stream format arrays, connection state, locks, and special `spec` data; misuse across special-device paths can cause type confusion. Quirk flags are broad behavioral switches and must be set before dependent stream initialization where needed.

## Test/Build Signals
There are no direct tests. Build validation comes from all OXFW objects compiling against the prototypes and structure layout. Runtime signals are correct quirk-dependent behavior and absence of unresolved symbols.
