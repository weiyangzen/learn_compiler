# Research: sources/linux/sound/pci/cs5535audio/cs5535audio_pcm.c

## Purpose

`cs5535audio_pcm.c` implements ALSA PCM playback and capture for the CS5535/CS5536 audio controller. It describes hardware constraints, builds looping DMA PRD descriptors, handles PCM open/prepare/trigger/pointer callbacks, and registers the PCM device.

## Important APIs and Data Structures

- `snd_cs5535audio_playback` and `snd_cs5535audio_capture` describe S16_LE stereo, mmap/interleaved/block-transfer constraints, continuous 4 kHz to 48 kHz rates, and descriptor limits.
- `CS5535AUDIO_DESC_LIST_SIZE` reserves PRD storage for up to `CS5535AUDIO_MAX_DESCRIPTORS`.
- `cs5535audio_build_dma_packets()` allocates descriptor DMA memory and builds one PRD per period plus a dummy jump descriptor back to the list start.
- Playback and capture DMA ops program BM0 and BM1 command, PRD, and pointer registers.
- `snd_cs5535audio_hw_params()`, `hw_free()`, `prepare()`, `trigger()`, and `pointer()` implement the ALSA PCM ops.
- `snd_cs5535audio_pcm()` creates one playback and one capture stream and assigns managed DMA buffers.

## Control Flow

Open copies the relevant hardware template into `runtime->hw`, restricts rates from the AC97 codec, stores the substream pointer, selects the matching `cs5535audio_dma` object as runtime private data, and forces integer periods. `hw_params` records buffer geometry and builds PRDs. `prepare` programs the AC97 DAC or ADC rate. `trigger` enables, pauses, resumes, or disables the selected DMA engine under `reg_lock`. `pointer` reads the BM hardware pointer, validates it against the ALSA DMA buffer, and converts bytes to frames. `hw_free` powers down the AC97 rate path and frees descriptor memory.

## Dependencies

The file depends on ALSA PCM and PCM params APIs, AC97 rate/power helpers, PCI DMA allocation, and the register/DMA definitions in `cs5535audio.h`. OLPC capture behavior is injected through header wrappers that are no-ops on non-OLPC builds.

## Integration Points

`cs5535audio.c` calls `snd_cs5535audio_pcm()` after AC97 mixer creation so codec rates are available. Interrupt handlers in the core file use the substream pointers set here to report periods. PM code reads each DMA ops table and saved PRD value when suspending/resuming streams.

## Risks

The PRD list uses 32-bit addresses and depends on the core driver's successful 32-bit DMA mask. Descriptor allocation asks for `CS5535AUDIO_DESC_LIST_SIZE + 1`, while the dummy descriptor strategy depends on there being space for `periods` plus one entry. `pointer` returns zero on out-of-range hardware pointers, which avoids crashing but can hide DMA corruption. Playback close does not clear `playback_substream`; correctness depends on stream shutdown and IRQ ordering.

## Test and Build Signals

Build signals are successful compilation with ALSA PCM and AC97 APIs. Runtime signals include successful PCM creation, `aplay`/`arecord` working at supported rates, period interrupts advancing without pointer range errors, pause/resume trigger behavior for playback, and clean descriptor allocation/free across repeated open/close cycles.
