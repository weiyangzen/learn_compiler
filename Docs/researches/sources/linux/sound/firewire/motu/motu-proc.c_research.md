# Research: sources/linux/sound/firewire/motu/motu-proc.c

## Purpose
This file creates ALSA procfs diagnostic nodes for MOTU FireWire devices. It exposes the current clock state and stream packet-format layout for inspection.

## Important APIs/Data Structures
The exported API is `snd_motu_proc_init()`. It uses ALSA `struct snd_info_entry` and `struct snd_info_buffer`, and device state from `struct snd_motu`. The local `clock_names` table maps `enum snd_motu_clock_source` values to printable strings.

## Control Flow
`snd_motu_proc_init()` creates a `firewire` directory under the card proc root and adds `clock` and `format` text nodes. Reading `clock` calls protocol-dispatched helpers to retrieve the current rate and source. Reading `format` refreshes packet-format caches, then prints transmit and receive message chunks, fixed chunks, and total PCM chunks for each clock rate.

## Dependencies
The file depends on ALSA info/proc helpers and on MOTU protocol helpers declared in `motu.h`. It reads `snd_motu_clock_rates`, `motu->spec`, and cached packet-format fields populated by protocol-specific code.

## Integration Points
It is initialized from `motu_probe()` after stream initialization. The output is useful for debugging PCM constraints in `motu-pcm.c` and packet setup in `motu-stream.c`.

## Risks
Proc reads silently return when protocol calls fail, so diagnostics may be empty without surfacing an error to userspace. `clock_names[source]` assumes protocol helpers return an enum value inside the table range.

## Test/Build Signals
No unit tests are present. Build coverage comes through the MOTU module. Runtime validation is checking `/proc/asound/card*/firewire/clock` and `format` while changing clock source, rate, and optical interface modes.
