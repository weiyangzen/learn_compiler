# Research: sources/linux/sound/firewire/oxfw/oxfw-proc.c

## Purpose
This file creates OXFW ALSA proc diagnostics showing supported and currently active stream formations.

## Important APIs/Data Structures
The exported API is `snd_oxfw_proc_init()`. It uses `struct snd_info_entry`, `struct snd_info_buffer`, `struct snd_oxfw_stream_formation`, and OXFW stream-format arrays.

## Control Flow
`snd_oxfw_proc_init()` creates a `firewire` proc directory and adds a `formation` node. Reading the node fetches the current input formation, prints all RX formats and marks the current one with `*`, then, if the device has output, repeats the process for TX formats.

## Dependencies
The file depends on ALSA info APIs and stream helpers `snd_oxfw_stream_get_current_formation()` and `snd_oxfw_stream_parse_format()`.

## Integration Points
`oxfw.c` initializes proc after PCM creation. The reported formations correspond directly to PCM constraints and stream reservation decisions in `oxfw-pcm.c` and `oxfw-stream.c`.

## Risks
Proc reads return early on current-formation errors, which can hide partial diagnostics. Invalid format entries are silently skipped.

## Test/Build Signals
Build coverage is through OXFW. Runtime validation is checking `/proc/asound/card*/firewire/formation` before and after stream-format/rate changes.
