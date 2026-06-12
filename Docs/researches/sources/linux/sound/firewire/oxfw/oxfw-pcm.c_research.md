# Research: sources/linux/sound/firewire/oxfw/oxfw-pcm.c

## Purpose
This file implements ALSA PCM support for OXFW devices, deriving supported rates and channel counts from discovered AV/C stream formats and routing PCM operations into the OXFW duplex stream layer.

## Important APIs/Data Structures
The exported API is `snd_oxfw_create_pcm()`. Local hardware rules use `struct snd_oxfw_stream_formation` and the `tx_stream_formats`/`rx_stream_formats` arrays. ALSA callbacks are stored in capture and playback `struct snd_pcm_ops`.

## Control Flow
Open installs format-derived PCM constraints and locks the stream. If another substream has reserved periods, it clamps the new stream to the current device formation and period/buffer sizes. `hw_params()` reserves TX or RX stream resources and increments `substreams_count`. `prepare()` starts duplex streaming and primes the relevant AMDTP stream. Triggers attach/detach PCM substreams, while pointer and ack use the AMDTP domain. Device creation exposes playback always and capture only when `has_output` is true.

## Dependencies
The file depends on ALSA PCM core, AMDTP AM824 constraints, OXFW stream parsing/discovery helpers, and domain stream pointer/ack helpers.

## Integration Points
`oxfw.c` calls `snd_oxfw_create_pcm()` after `snd_oxfw_stream_init_duplex()`. `oxfw-stream.c` supplies stream-format arrays and actual resource/stream management. Proc output in `oxfw-proc.c` reflects the same formations used for constraints.

## Risks
Format-derived constraints assume discovery produced valid, nonempty arrays. Channel rule duplicate handling uses a fixed-size list. PCM capabilities can be clamped by existing MIDI or PCM users because all substreams share one duplex domain.

## Test/Build Signals
There are no local tests. Runtime signals include `aplay`/`arecord` accepted formats matching proc formation output, correct behavior with devices lacking capture, and stable concurrent open/close behavior.
