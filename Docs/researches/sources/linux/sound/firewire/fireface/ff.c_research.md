# Research: sources/linux/sound/firewire/fireface/ff.c

## Purpose

Provides module registration, device matching, ALSA card setup, and lifecycle management for RME Fireface FireWire devices.

## Important APIs and Data Structures

Key elements are `snd_ff_probe()`, `snd_ff_update()`, `snd_ff_remove()`, `ff_card_free()`, `name_card()`, model specs for FF800/FF400/UFX/UCX/802, and the FireWire ID table.

## Control Flow

Probe allocates an ALSA card with `struct snd_ff`, initializes locks and wait queues, stores unit version/spec, registers transactions, names the card, initializes streams, proc, MIDI, PCM, hwdep, optional message parser, and registers the card. Update reregisters transactions and updates streams. Free destroys streams, unregisters transactions, frees parser, and drops the unit reference.

## Dependencies

Depends on FireWire bus APIs, ALSA card APIs, and all Fireface component creation functions declared in `ff.h`.

## Integration Points

This file binds FireWire hotplug IDs to the correct `snd_ff_spec`, selecting protocol callbacks and channel/MIDI capabilities used by the rest of the driver.

## Risks

Spec data drives many downstream array accesses, so wrong channel counts or MIDI addresses break streaming or MIDI. Probe order means transaction registration occurs before stream init; cleanup must tolerate partially initialized cards.

## Test and Build Signals

Signals include correct model matching, card names and GUIDs, successful creation of PCM/MIDI/hwdep/proc devices, and bus-reset recovery through the update callback.
