# Research: sources/linux/sound/pci/lola/lola_pcm.c

## Purpose

`lola_pcm.c` implements ALSA PCM support for Digigram Lola streams. It exposes playback and capture devices, configures hardware stream descriptors and BDL entries, synchronizes linked stream triggers, tracks stream state, and converts Lola stream interrupts into ALSA period notifications.

## Important APIs and Data Structures

- `lola_pcm_hw` describes supported mmap interleaved PCM formats: S16, S24, S32, and float, 8 kHz to 192 kHz, up to two channels per substream.
- `lola_pcm_ops` provides open, close, hw_params, hw_free, prepare, trigger, and pointer callbacks.
- `lola_create_pcm` allocates per-direction BDL pages, creates one ALSA PCM with capture/playback substreams, and preallocates SG buffers.
- `lola_init_pcm` and `lola_init_stream` parse stream widgets and cache NID, DSD index, and format capability.
- `lola_pcm_update` is called from the interrupt path to notify elapsed periods.

## Control Flow

Open reserves a stream under `open_mutex`, applies sample-rate and granularity constraints, and increments the rate reference count. Prepare resets previous stream state, reserves adjacent streams for multichannel use, builds BDL entries from the ALSA SG buffer, sets the global sample rate, sends format/channel stream IDs via codec verbs, programs the DSD BDL registers, starts FIFO prefill, and waits for readiness. Trigger computes an LRC timestamp and starts or stops all linked streams under `reg_lock`; pointer reads the DSD LPIB.

## Dependencies

The file depends on ALSA PCM APIs, DMA/SG buffer helpers, PCI DMA allocation, Lola DSD MMIO macros, and clock/codec helpers from other Lola files. It relies on stream counts and stream widget metadata parsed by `lola.c`.

## Integration Points

`lola.c` calls `lola_init_pcm` during topology parsing and `lola_create_pcm` during probe. The interrupt handler calls `lola_pcm_update` after clearing DSD status bits. `lola_clock.c` is integrated through `lola_set_sample_rate` during prepare.

## Risks

BDL setup is limited to eight entries; unsupported buffer/period combinations fail with `Too many BDL entries`. Multichannel streams reserve adjacent stream objects, so cleanup on `hw_free` is required to avoid stale `master/opened` state. Trigger synchronization depends on LRC granularity and linked substream iteration; incorrect timing can desynchronize multi-stream starts.

## Test and Build Signals

Expected signals are successful ALSA PCM creation named `Digigram Lola`, period constraints matching module granularity, successful prepare at supported rates, period elapsed callbacks on DSD BCIS interrupts, and clean stop/reset without `FIFO not ready`, `SRST not clear`, or BDL errors.
