# Research: sources/linux/sound/firewire/bebob/bebob_maudio.c

## Purpose
This file handles M-Audio BeBoB variants, including bootloader firmware cues, special FW1814/ProjectMix clock controls, stream formation synthesis, ALSA mixer controls, and metering layouts.

## Important APIs/Data Structures
`struct special_params` stores special-firmware clock source, digital format, lock state, and sync control ID. `snd_bebob_maudio_load_firmware()` sends bootloader cues. `snd_bebob_maudio_special_discover()` initializes special devices. Exported specs include `maudio_special_spec`, `maudio_fw410_spec`, `maudio_audiophile_spec`, `maudio_solo_spec`, `maudio_ozonic_spec`, and `maudio_nrv10_spec`.

## Control Flow
Bootloader handling checks firmware date, writes three cue quadlets, and expects the device to reset. Special discovery allocates params, initializes clock settings with a vendor AV/C command, adds controls, synthesizes stream formations, and sets MIDI port counts. Control put callbacks update device settings and refresh formations.

## Dependencies
The file depends on BeBoB command helpers, FCP AV/C transactions, direct FireWire transactions to M-Audio-specific addresses, ALSA control APIs, and proc meter readers.

## Integration Points
`bebob.c` calls firmware load for bootloader entries and special discovery for FW1814/ProjectMix. `bebob_stream.c` checks `maudio_special_quirk` to skip generic channel mapping and to ensure rate after stream startup.

## Risks
Special firmware can freeze on unsupported commands, so generic discovery is avoided. Clock and digital-format changes are rejected while streams are running. Meter formats mix big-endian 16-bit and 32-bit data and include device-specific channel swaps.

## Test/Build Signals
Build checks exported spec symbols and ALSA control callbacks. Runtime signals include bootloader cue acceptance, control creation, correct PCM/MIDI formations, sync-status reads, and usable meters for supported models.
