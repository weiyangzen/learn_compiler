# Research: sources/linux/sound/firewire/oxfw/oxfw.c

## Purpose
This is the OXFW FireWire driver entry point. It identifies Oxford OXFW970/971-based devices, configures model quirks, creates the ALSA card, initializes streaming and user interfaces, and handles bus reset/removal.

## Important APIs/Data Structures
The file defines vendor/model IDs, compatibility names, the FireWire `oxfw_id_table`, `struct fw_driver oxfw_driver`, and module init/exit functions. Probe-time device state is stored in `struct snd_oxfw`.

## Control Flow
Probe filters generic Loud entries by model string, allocates an ALSA card, initializes synchronization, names the card from config ROM and firmware ID, applies global quirks, discovers stream formats, detects model-specific quirks or special devices, initializes streams, creates PCM/proc/MIDI/hwdep devices, and registers the card. Bus reset calls `fcp_bus_reset()`, updates duplex streams under mutex, and reregisters SCS.1x addresses if needed. Removal frees the ALSA card.

## Dependencies
The file depends on FireWire core, ALSA card APIs, CSR/config-ROM helpers, `snd_fw_transaction()`, OXFW stream/proc/PCM/MIDI/hwdep helpers, and special speaker/SCS.1x helpers.

## Integration Points
This file is the root coordinator for OXFW. The id table maps supported devices to probe behavior, while `detect_quirks()` selects speaker controls, SCS.1x MIDI transactions, TASCAM FireOne extra MIDI ports, and stream quirks used by `oxfw-stream.c`.

## Risks
Quirk detection combines device IDs, firmware IDs, root-directory vendor/model fields, and strings, so inaccurate firmware/config-ROM data can select wrong behavior. Special devices reuse `oxfw->spec` for different private state types. Probe order means stream discovery happens before some quirks are applied.

## Test/Build Signals
Build validation is `snd-oxfw.o` with FireWire/ALSA support. Runtime signals include correct card naming, successful probe for id-table devices, expected quirks in stream behavior, bus reset recovery, and clean card teardown.
