# Research: sources/linux/sound/firewire/motu/motu.c

## Purpose
This is the MOTU FireWire driver entry point. It registers the FireWire unit driver, identifies supported MOTU models, creates the ALSA card, initializes all device services, and handles removal and bus updates.

## Important APIs/Data Structures
The file defines `snd_motu_clock_rates`, the FireWire `motu_id_table`, `struct fw_driver motu_driver`, and module init/exit functions. Probe-time state lives in `struct snd_motu`, with model behavior selected through `struct snd_motu_spec` pointers stored in the device-id table.

## Control Flow
`motu_probe()` allocates an ALSA card, binds `struct snd_motu` to the FireWire unit, initializes locks and wait queues, names the card from config ROM, registers transaction notifications, initializes duplex streams, creates proc, PCM, optional MIDI, and hwdep devices, allocates the proper DSP parser, then registers the card. Error paths free the ALSA card, triggering private cleanup. Removal frees the card after ALSA devices close. Bus updates reregister the async notification address.

## Dependencies
This file depends on FireWire core driver registration, ALSA card/device APIs, MOTU protocol specs from the protocol files, stream/proc/PCM/MIDI/hwdep helpers, and transaction registration.

## Integration Points
It is the root integration point for all MOTU files in this subset. The id table maps model version IDs to the protocol/spec data used by PCM, stream, and parser code.

## Risks
Probe setup order is significant: transaction and stream initialization must precede user-visible ALSA devices. Unsupported or misidentified model IDs will bind to wrong spec data. Bus update only reregisters transaction notification and does not explicitly restart streams in this file.

## Test/Build Signals
Build requires the complete MOTU driver objects and FireWire/ALSA infrastructure. Runtime signals include module load/unload, correct ALSA card names for every id-table model, clean probe failure unwinding, and notification address restoration after bus reset.
