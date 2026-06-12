# Research: sources/linux/sound/firewire/bebob/bebob.h

## Purpose
This header defines the shared BeBoB driver model, device specification hooks, AV/C BridgeCo command prototypes, and ALSA integration entry points used across the BeBoB sources.

## Important APIs/Data Structures
`struct snd_bebob` is the central device state, holding the ALSA card, FireWire unit, locks, model spec, MIDI port counts, TX/RX AMDTP streams, CMP connections, stream formations, hwdep lock state, M-Audio quirk storage, and AMDTP domain. `struct snd_bebob_spec` groups optional clock, rate, and meter specs. `struct snd_bebob_stream_formation` records PCM and MIDI channel counts by sample-rate entry.

## Control Flow
Submodules use the prototypes here to discover formats, initialize/reserve/start/stop streams, create ALSA devices, and expose proc/hwdep data. Inline helpers perform BeBoB information-register transactions and construct BridgeCo plug addresses.

## Dependencies
The header pulls in FireWire core headers, ALSA core/PCM/rawmidi/hwdep/info APIs, common FireWire helpers, FCP, ISO resources, AM824 AMDTP, and CMP.

## Integration Points
It is the ABI between BeBoB source files. Model-specific files export `snd_bebob_spec` objects that the main probe table references.

## Risks
Many fields are shared across interrupt, PCM, MIDI, and hwdep paths; misuse of `mutex` versus `spinlock` can race stream state or user lock notifications. Formation arrays must stay aligned with `snd_bebob_rate_table`.

## Test/Build Signals
Compile errors in this header surface broadly because every BeBoB object includes it. Runtime validation comes from successful stream discovery, PCM constraints, rawmidi port creation, and hwdep lock behavior.
