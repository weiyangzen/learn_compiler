# Research: sources/linux/sound/pci/emu10k1/emupcm.c

## Purpose
`emupcm.c` implements the ALSA PCM surfaces for EMU10K1/EMU10K2-class cards: standard playback, AC97 ADC capture, mic capture, multichannel EFX playback/capture, and legacy FX8010 patch-memory playback. It bridges ALSA `snd_pcm_ops` callbacks to EMU voice allocation, page-table-backed DMA mapping, hardware register programming, and interrupt callbacks that report period elapsed events.

## Important APIs and Data Structures
- Public constructors: `snd_emu10k1_pcm()`, `snd_emu10k1_pcm_multi()`, `snd_emu10k1_pcm_mic()`, and `snd_emu10k1_pcm_efx()`.
- PCM operation tables: `snd_emu10k1_playback_ops`, `snd_emu10k1_capture_ops`, `snd_emu10k1_efx_playback_ops`, `snd_emu10k1_capture_mic_ops`, `snd_emu10k1_capture_efx_ops`, and `snd_emu10k1_fx8010_playback_ops`.
- Runtime state is kept in `struct snd_emu10k1_pcm`, including allocated voices, optional extra interrupt voice, capture register selectors, mapped memory block, current pitch target, and running/resume position.
- Mixer runtime state uses `struct snd_emu10k1_pcm_mixer` arrays on `struct snd_emu10k1`, with send routing, send volume, attenuation, and back-pointers to active PCM streams.
- Hardware descriptions include `snd_emu10k1_playback`, `snd_emu10k1_capture`, `snd_emu10k1_capture_efx`, `snd_emu10k1_efx_playback`, and `snd_emu10k1_fx8010_playback`.
- EFX capture selection is exposed through the `"Captured FX8010 Outputs"` control and backed by `emu->efx_voices_mask`.

## Control Flow
PCM construction creates ALSA devices, assigns operation tables, sets names/subclasses, stores the resulting `struct snd_pcm *` on `emu`, and preallocates DMA buffers. Standard playback uses scatter-gather preallocation because EMU playback must also be represented in the chip's page table.

Open callbacks allocate `struct snd_emu10k1_pcm`, install hardware constraints, initialize mixer defaults, and register interrupt callback pointers on `emu` for capture paths. Playback `hw_params` allocates EMU voices through `snd_emu10k1_voice_alloc()`, allocates ALSA DMA pages, maps them through `snd_emu10k1_alloc_pages()`, and records the EMU-mapped start address. `hw_free` releases voices and the mapped memory block.

Prepare callbacks translate ALSA runtime format, channel count, period size, buffer size, and rate into EMU voice registers. Playback initializes normal voices plus an extra period-sized voice used only as an interrupt source. Capture prepare writes DMA base registers, computes the hardware buffer-size selector from `capture_buffer_sizes`, and builds capture control bits for AC97 ADC or EFX capture.

Trigger callbacks hold `emu->reg_lock`, then start/stop by muting or unmuting voices, committing pitch, enabling voice interrupts, and writing capture enable registers. Multichannel EFX playback tries synchronized voice start using loop-stop masks and retries `-EAGAIN` cases. Pointer callbacks read hardware current-address registers and compensate for cache/interpolator latency for playback; capture pointers read the active capture index register.

FX8010 playback is a separate path for patch-memory playback. It copies application data into external TRAM through `snd_pcm_indirect`, controls DSP GPR trigger/count/pointer registers, and registers an FX8010 IRQ handler for period notification.

## Dependencies
This file depends on ALSA PCM, control, and indirect PCM helpers; `struct snd_emu10k1` definitions and register macros from `<sound/emu10k1.h>`; voice allocation from `voice.c`; page-table memory mapping from `memory.c`; register access and interrupt enable helpers from `io.c`; and FX8010 IRQ registration helpers outside this file. It also depends on chip capability flags such as `audigy`, `emu_model`, `ca0151_chip`, and word-clock state.

## Integration Points
The main EMU card setup calls the exported PCM constructor functions to expose ALSA devices. The generic EMU IRQ handler calls capture callbacks and per-voice callbacks installed here. Mixer code interacts through `emu->pcm_mixer`, `emu->efx_pcm_mixer`, and control notifications that activate controls only while streams are open. Memory integration is via `snd_emu10k1_alloc_pages()` and `snd_emu10k1_free_pages()`, which make ALSA buffers visible to the hardware PTB.

## Risks
Playback correctness depends on subtle cache and interpolator compensation; off-by-one errors affect audible position and period timing. Voice allocation must keep stereo voice pairs aligned and must always free the extra interrupt voice. EFX voice-mask validation rejects some channel counts, and changing it can break fixed FXBUS capture ordering. The IOMMU workaround intentionally adjusts allocation size and `runtime->dma_bytes`, so buffer-size logic is fragile. Several paths write hardware under `reg_lock`; missing locking can race with IRQ and mixer updates.

## Test and Build Signals
Build coverage comes from compiling the EMU10K1 PCI driver with ALSA PCM support and chip variants that enable standard, mic, EFX, and Audigy/E-MU code paths. Runtime signals include successful creation of PCM devices named `"ADC Capture/Standard PCM Playback"`, `"Multichannel Playback"`, `"Mic Capture"`, and `"Multichannel Capture/PT Playback"`, period interrupts during playback/capture, and absence of `snd_BUG()` failures for unsupported rates or buffer-size selectors. Practical tests are ALSA playback/capture at constrained rates, EFX capture channel-mask changes, suspend/resume of active streams, and FX8010 playback transfer/ack behavior.
