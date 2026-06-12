# Research: sources/linux/sound/ppc/beep.c

## Purpose
This file implements PowerMac system beep playback using the normal PMAC PCM DMA engine. It registers an input sound device for bell/tone events and an ALSA mixer control for beep volume.

## Important APIs/Data Structures
- `struct pmac_beep` stores beep playback state, volume, generated waveform metadata, coherent DMA buffer, DMA address, and input device.
- `snd_pmac_attach_beep()` allocates resources, registers the input device, and adds `Beep Playback Volume`.
- `snd_pmac_beep_stop()` and `snd_pmac_detach_beep()` stop and free beep resources.
- `snd_pmac_beep_event()` handles `EV_SND`, `SND_BELL`, and `SND_TONE`.
- `beep_wform[]` is a 256-sample waveform template scaled by volume into a stereo buffer.

## Control Flow
Attach allocates `struct pmac_beep`, a coherent DMA buffer, and an input device, initializes input capabilities, adds the mixer control, stores the beep object in `chip->beep`, and registers the input device. On a tone event, the handler rejects unsupported events, stops playback for zero frequency, computes a PMAC rate index near 22.05 kHz, prevents overlap with normal playback/capture or an existing beep, generates or reuses waveform samples, then starts DMA through `snd_pmac_beep_dma_start()` under `reg_lock`.

## Dependencies
The file depends on ALSA control APIs, Linux input subsystem, PCI DMA allocation, and PMAC helpers declared in `pmac.h` and implemented in `pmac.c`. It assumes the playback DBDMA engine is available for exclusive beep use.

## Integration Points
`powermac.c` calls `snd_pmac_attach_beep()` when the module parameter enables beep support. `pmac.c` provides `snd_pmac_beep_dma_start()` and `snd_pmac_beep_dma_stop()`, stops beep before normal PCM trigger, and detaches beep during chip free.

## Risks
The beep path shares playback DMA with normal audio, so locking and running checks must prevent concurrent access. Frequency bounds force out-of-range requests to 1000 Hz. The coherent buffer is fixed at 512 stereo frames, so waveform generation must keep `nsamples` within that buffer.

## Test/Build Signals
Build requires input and DMA APIs selected by `SND_POWERMAC`. Runtime signals include an input device named `PowerMac Beep`, a `Beep Playback Volume` ALSA control, audible bell/tone events when PCM is idle, immediate stop on zero-frequency events, and no interference with active PCM playback/capture.
