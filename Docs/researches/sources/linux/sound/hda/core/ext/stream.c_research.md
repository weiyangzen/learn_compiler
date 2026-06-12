# Research: sources/linux/sound/hda/core/ext/stream.c

## Purpose
This file implements extended HD-audio stream management for host/link decoupling, processing-pipe stream setup, stream assignment/release for coupled, host, link, and compressed streams, and Apollo Lake host-stream setup quirks.

## Important APIs/Data Structures
- `snd_hdac_ext_stream_init_all()` allocates and initializes `struct hdac_ext_stream` objects.
- `snd_hdac_ext_stream_free_all()` decouples, removes, and frees extended streams.
- `snd_hdac_ext_stream_decouple()` and `_locked()` toggle processing-pipe decoupling for a stream.
- `snd_hdac_ext_stream_start()`, `snd_hdac_ext_stream_clear()`, `snd_hdac_ext_stream_reset()`, and `snd_hdac_ext_stream_setup()` operate on link-side PPLC registers.
- `snd_hdac_ext_stream_assign()` assigns coupled, host, or link streams for PCM.
- `snd_hdac_ext_stream_release()` releases the assigned stream by type.
- `snd_hdac_ext_cstream_assign()` assigns a host stream for compressed audio.

## Control Flow
Stream initialization optionally records PPHC/PPLC register addresses from `bus->ppcap`, initializes the embedded base `hdac_stream`, and chooses a host setup callback; Apollo Lake setup temporarily couples the stream, runs normal setup, then decouples again. Assignment chooses the path by stream type: coupled delegates to base stream assignment, host finds an unopened same-direction stream and marks it opened/substream, and link finds an unlocked same-direction stream and marks it link-locked. Both host and link assignment decouple the stream under `reg_lock`. Release clears only the side being released and recouples when the other side is not in use.

## Dependencies
The file depends on base HDA stream APIs, HDA extended register definitions, PCI IDs for Apollo Lake detection, PCM/compress stream structures, and `bus->ppcap` for processing-pipe operations.

## Integration Points
Extended HDA controller/ASoC users call this layer when a controller exposes processing-pipe capability and needs separate host DMA and link DMA control. It works with `ext/controller.c` link stream routing and base `stream.c` host stream programming.

## Risks
Most extended stream operations require `bus->ppcap`; assignment returns NULL and logs an error if the capability is absent. Host/link split state uses `hstream.opened`, `link_locked`, `substream`, `link_substream`, and `cstream`; release paths must match assignment type to avoid leaks or premature recoupling. The reset helper does bounded polling but does not return an error if hardware fails to leave reset.

## Test/Build Signals
Runtime signals include successful stream allocation for each direction, correct decouple bits in PPCTL, valid host/link stream assignment under concurrent PCM use, clean release and recoupling, and working compressed stream assignment. Apollo Lake should exercise the special host setup path.
