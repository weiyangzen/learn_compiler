# Research: sources/linux/sound/firewire/bebob/bebob.c

## Purpose
This is the main BeBoB FireWire driver entry point. It matches supported devices, allocates the ALSA card, discovers stream capabilities, creates ALSA interfaces, and registers the `fw_driver`.

## Important APIs/Data Structures
Module parameters `index`, `id`, and `enable` control ALSA card allocation. `bebob_id_table` maps vendor/model IDs to `snd_bebob_spec` instances. `name_device()` fills ALSA card identity from FireWire config ROM and BeBoB information registers. `detect_quirks()` sets stream quirks for selected M-Audio models.

## Control Flow
`bebob_probe()` selects a spec, possibly triggers M-Audio firmware loading, reserves a card index, initializes `struct snd_bebob`, names the device, discovers formats, initializes duplex streams, creates proc/MIDI/PCM/hwdep devices, and registers the card. `bebob_update()` handles bus reset only by resetting FCP state. `bebob_remove()` frees the card and blocks until ALSA devices close.

## Dependencies
The file depends on `bebob.h`, FireWire config ROM helpers, ALSA card registration, FCP reset handling, and model-specific specs from the other BeBoB objects.

## Integration Points
It connects FireWire bus matching to all BeBoB submodules. The spec selected here controls clock/rate/meter behavior used later by stream, PCM, and proc code.

## Risks
Probe behavior is table-sensitive; wrong `driver_data` can select incompatible clock or metering logic. M-Audio bootloader handling intentionally returns before card creation. The special bus reset workaround for FW1814/ProjectMix delays usable I/O until a later update.

## Test/Build Signals
Build requires all referenced spec symbols and helper functions to link. Runtime signals include probe success, populated ALSA card names, discovered stream formations, and successful `snd_card_register()`.
