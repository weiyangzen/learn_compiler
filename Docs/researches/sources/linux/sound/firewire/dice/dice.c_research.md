# Research: sources/linux/sound/firewire/dice/dice.c

## Purpose
This is the main DICE FireWire driver entry point. It matches devices, validates DICE identity, initializes transactions and streams, detects formats, creates ALSA interfaces, and registers the driver.

## Important APIs/Data Structures
`dice_id_table` maps vendor/model IDs to detector callbacks. `check_dice_category()` validates config ROM layout for generic DICE devices. `dice_card_strings()` fills ALSA card names from DICE nickname and FireWire config ROM. `dice_probe()` orchestrates card setup.

## Control Flow
Probe optionally checks DICE category, allocates an ALSA card, selects a detector, initializes locks and completions, initializes transactions, checks clock capabilities, names the card, detects formats, initializes duplex streams, creates proc/PCM/MIDI/hwdep devices, and registers the card. Bus reset reinitializes notification ownership and forces stream update.

## Dependencies
The file depends on ALSA card APIs, FireWire driver registration, DICE transaction/stream/proc/PCM/MIDI/hwdep modules, and vendor detector functions.

## Integration Points
It binds FireWire matching to all DICE submodules. Detector choice determines PCM/MIDI shape, and transaction initialization must precede format detection.

## Risks
Generic category validation rejects devices whose GUID layout does not match DICE rules unless they have explicit entries. Some M-Audio/Avid models disable DICE dual-wire behavior. Device table accuracy is critical.

## Test/Build Signals
Runtime signals include successful probe, usable ALSA card names, detected clock capabilities, created PCM/MIDI/hwdep/proc nodes, and stream reinitialization handling on bus reset.
