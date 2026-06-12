# Research: sources/linux/sound/firewire/tascam/tascam.h

## Purpose
This header defines the shared TASCAM FireWire driver state, model specs, register map, clock enum, async MIDI structures, and function declarations.

## Important APIs/Data Structures
Important structures are `struct snd_tscm_spec`, `struct snd_fw_async_midi_port`, and `struct snd_tscm`. It defines maximum MIDI port counts, hwdep queue count, TASCAM register offsets, and `enum snd_tscm_clock`. It declares AMDTP, stream, MIDI, transaction, proc, PCM, and hwdep APIs.

## Control Flow
The header includes small inline helpers to start and finish an async MIDI port. `snd_fw_async_midi_port_run()` sets the substream and schedules work when no error is present; `finish()` clears the substream, cancels work, and resets error state.

## Dependencies
It includes Linux device/FireWire/module/mutex/slab/compat/signal headers, ALSA core/info/PCM/firewire/hwdep/rawmidi headers, and local FireWire library, AMDTP stream, and iso-resource headers.

## Integration Points
All Tascam source files include this header. It binds model identification, stream register programming, AMDTP packet handling, hwdep events, and async MIDI transaction support.

## Risks
`struct snd_tscm` is shared mutable state across interrupt, workqueue, stream, hwdep, and PCM contexts, so locking discipline is essential. Fixed maximum MIDI arrays must cover all model specs. The register map documents some offsets as uncertain or unknown.

## Test/Build Signals
There are no direct tests. Build validation comes from all Tascam objects compiling against the declarations. Runtime signals include correct stream, MIDI, and hwdep behavior using the shared state layout.
