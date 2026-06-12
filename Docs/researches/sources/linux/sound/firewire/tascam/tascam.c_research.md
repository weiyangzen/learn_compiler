# Research: sources/linux/sound/firewire/tascam/tascam.c

## Purpose
This is the TASCAM FireWire driver entry point. It identifies supported FW-1884, FW-1082, and FW-1804 devices, creates the ALSA card, initializes transactions/streams/user devices, and handles bus updates/removal.

## Important APIs/Data Structures
The file defines `model_specs`, the FireWire `snd_tscm_id_table`, `struct fw_driver tscm_driver`, and module init/exit functions. `struct snd_tscm_spec` records per-model ADAT/S/PDIF support, analog PCM channel counts, and MIDI port counts.

## Control Flow
Probe allocates an ALSA card, binds `struct snd_tscm` to the FireWire unit, initializes locks and wait queue, identifies the model string from config ROM, registers MIDI transactions, initializes duplex streams, creates proc, PCM, MIDI, and hwdep devices, then registers the card. Bus update reregisters transaction addresses and aborts active streams under mutex. Removal frees the card after ALSA devices are released.

## Dependencies
The file depends on FireWire core driver registration, ALSA card APIs, config-ROM access, Tascam transaction/stream/proc/PCM/MIDI/hwdep helpers, and model specs declared locally.

## Integration Points
It is the root coordinator for all Tascam files in this subset. Model specs drive PCM channel counts, stream channel enable masks, and rawmidi port counts.

## Risks
Model identification reads a fixed config-ROM location and requires at least 30 quadlets, so unusual ROM layouts fail probe. FE-8 is deliberately unsupported even though nearby comments describe its registers. Probe ordering creates transaction and stream resources before user-visible devices.

## Test/Build Signals
Build validation is the Tascam module. Runtime signals include correct model identification/card naming, successful probe for id-table versions, clean bus reset recovery, and teardown without leaked transactions or streams.
