# Research: sources/linux/sound/firewire/digi00x/digi00x.c

## Purpose

Provides the FireWire driver binding and ALSA card lifecycle for Digidesign Digi 002/003 console and rack models.

## Important APIs and Data Structures

Important functions are `snd_dg00x_probe()`, `snd_dg00x_update()`, `snd_dg00x_remove()`, `dg00x_card_free()`, and `name_card()`. The device table matches Digidesign vendor/version plus console or rack model IDs.

## Control Flow

Probe allocates an ALSA card with embedded `struct snd_dg00x`, initializes locks and wait queues, names the card from the CSR model string, initializes streams, proc, PCM, MIDI, hwdep, async transactions, and finally registers the card. Update reregisters transactions and updates streams under the mutex. Remove frees the card.

## Dependencies

Depends on Linux FireWire bus driver APIs, ALSA card APIs, and Digi00x subsystem entry points declared in `digi00x.h`.

## Integration Points

This is the module-level integration point that connects hotplug, bus reset, and removal to the Digi00x PCM/MIDI/hwdep/proc/stream/transaction components.

## Risks

Probe ordering matters because card private cleanup destroys streams and transactions. Any failure after `fw_unit_get()` relies on `snd_card_free()` to unwind correctly. Bus updates need both transaction reregistration and stream resource updates.

## Test and Build Signals

Signals are module load/unload, device ID match, card registration, clean probe error unwinding, and successful recovery from FireWire bus reset.
