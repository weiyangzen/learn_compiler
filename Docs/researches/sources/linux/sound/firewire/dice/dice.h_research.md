# Research: sources/linux/sound/firewire/dice/dice.h

## Purpose
This header defines the shared DICE driver state, constants, transaction wrappers, stream lifecycle APIs, ALSA creation hooks, and vendor format detector prototypes.

## Important APIs/Data Structures
`struct snd_dice` holds ALSA/FireWire identity, locks, DICE section offsets, clock capabilities, cached TX/RX PCM/MIDI formats, notification handler state, hwdep lock state, ISO resources, AMDTP streams, streaming flags, clock completion, substream count, and AMDTP domain. `enum snd_dice_rate_mode` groups rates into low/middle/high modes.

## Control Flow
Submodules use this header to read/write DICE registers, get/set streaming enable, reserve/start/stop/update duplex streams, create PCM/MIDI/hwdep/proc interfaces, and detect model-specific formats.

## Dependencies
The header includes Linux FireWire, completion, locking, ALSA control/core/PCM/rawmidi/hwdep/info APIs, AM824 AMDTP, ISO resources, common FireWire helpers, and `dice-interface.h`.

## Integration Points
It is the internal ABI for all DICE objects. The main driver, stream manager, transaction layer, ALSA frontends, proc diagnostics, and vendor detectors all share this state.

## Risks
The shared arrays are indexed by stream and rate mode; detector mistakes propagate into PCM constraints and resource allocation. Lock state crosses interrupt, hwdep, PCM, and MIDI paths.

## Test/Build Signals
Compile coverage is broad because all DICE sources include this header. Runtime signals include coherent stream format caches, notification delivery, and matching PCM/MIDI devices.
