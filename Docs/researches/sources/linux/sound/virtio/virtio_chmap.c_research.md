# Research: sources/linux/sound/virtio/virtio_chmap.c

## Purpose
This file parses VirtIO channel-map configuration and creates ALSA channel-map controls for VirtIO PCM devices and streams.

## Important APIs/Data Structures
It defines `g_v2a_position_map`, mapping `VIRTIO_SND_CHMAP_*` positions to ALSA `SNDRV_CHMAP_*` values. Public APIs are `virtsnd_chmap_parse_cfg()` and `virtsnd_chmap_build_devs()`. It uses `struct virtio_snd_chmap_info`, `struct virtio_pcm`, and `struct virtio_pcm_stream`.

## Control Flow
Parsing reads the `chmaps` count from virtio config, allocates `snd->chmaps`, queries device info through `virtsnd_ctl_query_info()`, finds or creates a PCM object per HDA function node ID, and increments per-stream channel-map counts by direction. Building allocates per-stream ALSA chmap arrays, fills each entry by converting VirtIO positions to ALSA positions, then calls `snd_pcm_add_chmap_ctls()` for streams whose PCM devices exist.

## Dependencies
It depends on virtio config access, control-message querying, ALSA channel-map APIs, and PCM helper functions from the VirtIO PCM implementation.

## Integration Points
`virtio_card.c` calls parse after PCM parse and build after PCM devices are built. Channel-map controls attach to `vpcm->pcm`, so PCM object creation must precede control creation.

## Risks
Unknown directions or out-of-range positions fail initialization. Channels beyond the ALSA map array are truncated. The first parse pass mutates per-stream counts, then build resets and reuses them as fill indices, so ordering is important.

## Test/Build Signals
Build requires PCM helper symbols. Runtime tests should include no chmaps, playback/capture chmaps, invalid direction, invalid position, multiple maps per stream, and ALSA control visibility with correct channel labels.
