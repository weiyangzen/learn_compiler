# Research: sources/linux/drivers/staging/vc04_services/bcm2835-audio/bcm2835-pcm.c

## Purpose
`bcm2835-pcm.c` implements ALSA PCM playback support for the BCM2835 audio driver. It defines hardware constraints, opens/closes firmware audio streams, prepares playback parameters, transfers DMA-buffer data through the VCHIQ transport, tracks playback position, and creates PCM devices.

## Important APIs/Data Structures
The exported functions are `snd_bcm2835_new_pcm()` and `bcm2835_playback_fifo()`. Important static data includes `snd_bcm2835_playback_hw`, `snd_bcm2835_playback_spdif_hw`, `snd_bcm2835_playback_ops`, and `snd_bcm2835_playback_spdif_ops`. Runtime state lives in `struct bcm2835_alsa_stream`, especially `pcm_indirect`, `pos`, `period_offset`, `buffer_size`, `period_size`, `draining`, and `interpolate_start`.

## Control Flow
Open allocates a stream, enforces substream/SPDIF exclusivity, opens the VCHIQ audio instance, installs runtime hardware constraints, and marks the substream open. Prepare sends firmware parameters, initializes indirect PCM bookkeeping, and resets positions. ALSA ack transfers pending playback data through `bcm2835_audio_write()`. Trigger starts, drains, or stops firmware playback. Firmware completion callbacks call `bcm2835_playback_fifo()`, which advances position and raises period elapsed events.

## Dependencies
The file depends on ALSA PCM, PCM indirect helpers, IEC958 constants, kernel allocation, interrupts, and `bcm2835.h`. Transport functions are implemented in `bcm2835-vchiq.c`.

## Integration Points
`bcm2835.c` calls `snd_bcm2835_new_pcm()` when creating HDMI and headphone cards. `bcm2835-vchiq.c` calls `bcm2835_playback_fifo()` after VideoCore completion messages to synchronize ALSA playback progress.

## Risks
SPDIF open rejects all other opens when `chip->opened` is nonzero. Playback position depends on firmware completion messages and interpolation; missed callbacks can cause XRUN or inaccurate delay reporting. `snd_pcm_indirect_playback_transfer()` relies on correct `bcm2835_audio_write()` behavior and buffer-size accounting.

## Test/Build Signals
Build validation requires ALSA PCM indirect helpers and VCHIQ transport prototypes. Runtime tests include opening regular and SPDIF devices, preparing U8/S16_LE formats within rate/channel limits, playing audio, receiving period elapsed notifications, draining cleanly, and handling XRUN when firmware reports excessive consumed bytes.
