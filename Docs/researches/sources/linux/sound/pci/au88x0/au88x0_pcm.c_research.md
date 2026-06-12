# Research: sources/linux/sound/pci/au88x0/au88x0_pcm.c

## Purpose
`au88x0_pcm.c` provides ALSA PCM devices for Vortex playback and capture paths: ADB, SPDIF, A3D, WT, and I2S. It defines hardware constraints, allocates DMA routes through the core, handles PCM prepare/trigger/pointer callbacks, and creates SPDIF and per-substream volume controls.

## Important APIs/Data Structures
The file defines `snd_vortex_playback_hw_adb`, `snd_vortex_playback_hw_a3d`, `snd_vortex_playback_hw_spdif`, and `snd_vortex_playback_hw_wt`. The main callbacks are `snd_vortex_pcm_open`, `snd_vortex_pcm_hw_params`, `snd_vortex_pcm_hw_free`, `snd_vortex_pcm_prepare`, `snd_vortex_pcm_trigger`, `snd_vortex_pcm_pointer`, and `snd_vortex_new_pcm`. PCM type is stored through `VORTEX_PCM_TYPE(pcm)`.

## Control Flow
Open applies integer/power-of-two/step constraints and selects the hardware template by PCM type and chip variant. `hw_params` allocates ADB or WT routes and configures DMA period/page metadata. `prepare` programs DMA format, direction, start buffer, and SRC rate for non-SPDIF ADB streams. Trigger starts, stops, pauses, or resumes the selected FIFO. Pointer reads linear DMA position and converts bytes to frames. `snd_vortex_new_pcm` creates PCM devices, preallocates SG buffers, installs chmap controls, SPDIF controls, and inactive PCM volume controls.

## Dependencies
The file depends on ALSA PCM/control helpers, `sound/asoundef.h` IEC958 definitions, and core helpers from `au88x0_core.c` for route allocation, DMA programming, SRC setup, SPDIF initialization, and mixer volume updates.

## Integration Points
The parent driver calls `snd_vortex_new_pcm` for each exposed PCM class. Core IRQ handling calls `snd_pcm_period_elapsed` on streams whose `substream` pointers were assigned by `hw_params`. Per-substream volume controls update mixer input gains using route metadata stored in `vortex->pcm_vol`.

## Risks
`VORTEX_PCM_TYPE` writes into `pcm->name[40]`, an intentional hack that depends on name storage layout. WT support is marked incomplete. SPDIF sample-rate changes reinitialize hardware but open constraints depend on cached `vortex->spdif_sr`. `hw_params` route teardown calls the same allocator with existing DMA state and must keep resource maps consistent.

## Test/Build Signals
Build coverage should include all chip variants to exercise conditional PCM types. Runtime signals include correct ALSA device creation, SG buffer allocation, valid channel maps, active/inactive PCM volume notifications, stable period interrupts, pointer wrap at buffer size, and SPDIF controls correctly limiting 32/44.1/48 kHz.
