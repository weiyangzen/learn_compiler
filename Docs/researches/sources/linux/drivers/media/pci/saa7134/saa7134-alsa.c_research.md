# Research: sources/linux/drivers/media/pci/saa7134/saa7134-alsa.c

## Purpose

This file implements the ALSA PCM capture interface for SAA7133/SAA7134/SAA7135 PCI video capture devices. It exposes DMA audio capture as an ALSA sound card, bridges ALSA PCM callbacks onto the existing SAA7134 DMA/page-table machinery, adds mixer controls for input volume and capture source, and hooks a shared interrupt handler into the SAA7134 audio DMA completion path.

The module is initialized with `late_initcall()` so ALSA is available before SAA7134 devices are converted into ALSA cards. It also assigns `saa7134_dmasound_init` and `saa7134_dmasound_exit` callback pointers so the core SAA7134 driver can create or remove ALSA devices for cards discovered after this module is loaded.

## Important APIs/Data Structures

`snd_card_saa7134_t` is the per-ALSA-card private structure. It stores the `struct snd_card`, mixer lock and state, capture-source controls, PCI/SAA7134 device pointers, I/O base, IRQ, and whether mute was enabled before capture opened.

`snd_card_saa7134_pcm_t` is the ALSA runtime private data for a capture substream. It mainly binds an ALSA substream to the associated `struct saa7134_dev`.

`dev->dmasound` is the shared SAA7134 DMA-audio state defined in `saa7134.h`. This file fills fields such as `blocks`, `blksize`, `bufsize`, `vaddr`, `sglist`, `sglen`, `pt`, `dma_blk`, `read_count`, `read_offset`, `rate`, `input`, and `substream`.

`snd_card_saa7134_capture_ops` registers the ALSA PCM callbacks: open, close, hardware-params allocation, hardware-free, prepare, trigger, pointer, and mmap page lookup.

`snd_card_saa7134_capture` declares the PCM capabilities. Capture is restricted to 32 kHz, one or two channels, interleaved/mmap-capable buffers, selected 8-bit and 16-bit signed/unsigned formats, 64-byte to 256 KiB periods, and up to 256 KiB advertised buffer bytes. `hw_params` additionally enforces period size between `0x100` and `0x10000`, at least four periods, and a total DMA size no larger than 1 MiB.

`SAA713x_VOLUME` and `SAA713x_CAPSRC` build ALSA mixer controls for video/tuner, line 1, and line 2. Capture-source controls are booleans, while volume controls are two-channel integer controls with a 0..20 range.

Module parameters `index[]`, `id[]`, and `enable[]` follow ALSA multi-card conventions. Only `index` and `enable` are declared as module parameter arrays in this file.

## Control Flow

Module initialization in `saa7134_alsa_init()` installs SAA7134 DMA-sound init/exit callbacks, logs module load, then walks `saa7134_devlist`. SAA7130 devices are skipped because they do not support digital audio; other devices are passed to `alsa_device_init()`. Module exit frees any registered ALSA cards and clears the callback pointers.

`alsa_device_init()` stores the SAA7134 device in `dev->dmasound.priv_data` and calls `alsa_card_saa7134_create()`. Card creation allocates an ALSA card, initializes locks, stores the SAA7134/PCI pointers, requests the shared IRQ with `devm_request_irq()`, initializes the DMA-sound mutex, creates mixer controls, creates one capture PCM device, names the card, registers it, and saves it in `snd_saa7134_cards[devnum]`.

Opening capture through `snd_card_saa7134_capture_open()` resets read counters, derives the initial DMA audio input from the current video input's `amux`, allocates `snd_card_saa7134_pcm_t`, installs runtime hardware limits, unmutes the TV audio path if needed, and constrains periods to integer values with a step of two.

`snd_card_saa7134_hw_params()` owns DMA buffer setup. If an existing buffer has incompatible shape, it frees the page table, unmaps the scatterlist, and releases the vmalloc buffer. It then records the requested period count/size, allocates a vmalloc_32 buffer, builds a scatterlist from vmalloc pages, maps it for `DMA_FROM_DEVICE`, allocates and builds the SAA7134 page table, and forces ALSA `runtime->dma_area` to point at the SAA7134-managed buffer.

`snd_card_saa7134_capture_prepare()` programs audio sample format and block size registers according to the selected chip family. SAA7134 uses `SAA7134_NUM_SAMPLES*` and `SAA7134_AUDIO_FORMAT_CTRL`; SAA7133/SAA7135 use `SAA7133_NUM_SAMPLES` and `SAA7133_AUDIO_CHANNEL`. It then programs DMA channel 6 base addresses, pitch, and control bits, stores the runtime sample rate, and applies the active capture source.

`snd_card_saa7134_capture_trigger()` starts or stops DMA by setting `dev->dmasound.dma_blk` and `dma_running` through `saa7134_dma_start()` or `saa7134_dma_stop()`, then calls `saa7134_set_dmabits()` to update hardware DMA enable state.

The shared IRQ handler `saa7134_alsa_irq()` loops up to ten times while `SAA7134_IRQ_REPORT_DONE_RA3` is present. It acknowledges the report bit and calls `saa7134_irq_alsa_done()`. The completion handler validates the expected odd/even buffer, checks for overrun using `read_count`, programs the next DMA base address, advances `dma_blk`, increments `read_count`, records the active recording register, and calls `snd_pcm_period_elapsed()` when at least one ALSA period has accumulated. On overrun it drops the spinlock and reports an ALSA xrun via `snd_pcm_stop_xrun()`.

`snd_card_saa7134_capture_pointer()` is ALSA's hardware pointer callback. It consumes one period from `read_count`, advances `read_offset`, wraps at `bufsize`, and returns the current frame offset.

`snd_card_saa7134_hw_free()` and `snd_card_saa7134_capture_close()` tear down buffer state and restore mute if capture open had cleared it. Runtime private data is released by `snd_card_saa7134_runtime_free()`.

Mixer control writes flow through `snd_saa7134_volume_put()` and `snd_saa7134_capsrc_put()`. Volume changes update software state and selected analog mute/attenuation bits. Capture-source changes update `dev->dmasound.input`, configure chip-specific analog or demodulator routing registers, and notify ALSA controls when source selection changes.

## Dependencies

The file depends on SAA7134 core structures and helpers from `saa7134.h` and register definitions from `saa7134-reg.h`. Important helper calls include `saa_readl()`, `saa_writel()`, `saa_writeb()`, `saa_andorb()`, `saa_dsp_writel()`, `saa7134_set_dmabits()`, `saa7134_pgtable_alloc()`, `saa7134_pgtable_build()`, `saa7134_pgtable_free()`, and `saa7134_tvaudio_setmute()`.

It depends on ALSA core, control, and PCM APIs such as `snd_card_new()`, `snd_card_register()`, `snd_card_free()`, `snd_pcm_new()`, `snd_pcm_set_ops()`, `snd_ctl_new1()`, `snd_ctl_add()`, `snd_ctl_notify()`, `snd_pcm_period_elapsed()`, `snd_pcm_stop_xrun()`, `snd_pcm_hw_constraint_integer()`, and `snd_pcm_hw_constraint_step()`.

It uses Linux DMA/scatterlist/vmalloc mechanisms: `vmalloc_32()`, `vzalloc()`, `vmalloc_to_page()`, `sg_init_table()`, `sg_set_page()`, `dma_map_sg()`, and `dma_unmap_sg()`.

The module references global SAA7134 state: `saa7134_devlist`, `saa7134_boards`, `saa7134_dmasound_init`, and `saa7134_dmasound_exit`.

## Integration Points

ALSA integration is through a dynamically registered `struct snd_card` and one capture-only PCM device named `"SAA7134 PCM"`.

SAA7134 core integration is through the `saa7134_dmasound_init` and `saa7134_dmasound_exit` function pointers, `dev->dmasound` shared state, the global device list, and SAA7134 page-table/DMA helper functions.

Hardware integration centers on DMA channel 6, the `SAA7134_IRQ_REPORT_DONE_RA3` interrupt bit, SAA7134/SAA7133 audio format registers, analog I/O selection registers, SAA7133 digital crossbar registers, and PCI shared IRQ registration.

Audio routing integration depends on the current V4L input's `amux` value when PCM capture opens. The ALSA mixer controls can later override active capture source and line/tuner routing.

Power/user-experience integration is visible in mute handling: capture open temporarily clears `dev->ctl_mute`, and close restores it only if this ALSA path was responsible for unmuting.

## Risks

The DMA buffer is vmalloc-backed and then exposed to ALSA as `runtime->dma_area`; comments note this is a workaround instead of using ALSA's own DMA allocation. This makes correct scatterlist mapping, page-table building, mmap page callbacks, and teardown ordering critical.

`snd_card_saa7134_hw_params()` advertises a 256 KiB maximum buffer in `snd_pcm_hardware` but accepts up to 1 MiB total size. That mismatch may be intentional legacy behavior, but it is a point to verify if userspace constraint negotiation changes.

IRQ and pointer accounting share `read_count` and `read_offset`. The IRQ path uses `dev->slock`, while the pointer path updates counters without taking that lock. This existing design depends on ALSA callback and interrupt timing assumptions and is sensitive to race-related regressions.

The IRQ handler loops up to ten times and then only logs a debug message. Persistent report bits or missed acknowledgements can cause repeated interrupts or lost capture progress.

The capture-source setter refuses to deactivate the active capture source. That preserves one active source but can surprise userspace mixer tools that expect capture switches to be independently disableable.

Register programming differs across SAA7134 and SAA7133/SAA7135. Changes to format, sign, endian, source, or rate handling can silently break only one chip family.

Card indexing uses `dev->nr` as an index into `snd_saa7134_cards[]`; creation fails for `devnum >= SNDRV_CARDS`, and exit assumes the same numbering remains stable.

`devm_request_irq()` is tied to the PCI device, while ALSA card lifetime is managed separately with `snd_card_free()`. The private IRQ cookie is `&dev->dmasound`, so code must ensure `dev->dmasound.priv_data` and ALSA card state are coherent during removal.

## Test/Build Signals

Build coverage should include the SAA7134 ALSA configuration and catch missing symbols from ALSA, SAA7134 core, register helpers, PCI IDs, DMA mapping, and vmalloc APIs.

Runtime load should log `"saa7134 ALSA driver for DMA sound loaded"` and either report no cards, skip SAA7130 digital audio, or register cards with messages containing `"/alsa:"` and the ALSA card index.

A functional smoke test is opening the ALSA capture PCM for a supported SAA7133/SAA7134/SAA7135 card at 32 kHz with one or two channels and a supported sample format, then verifying that DMA starts on trigger, periods advance, and capture stops cleanly without xrun messages.

Mixer smoke tests should verify the presence of `"Video Volume"`, two `"Line Volume"` controls, `"Video Capture Switch"`, and two `"Line Capture Switch"` controls, plus source changes between tuner, line 1, and line 2.

Teardown signals include clean `snd_card_free()` on module unload or device exit, `saa7134_dmasound_init` and `saa7134_dmasound_exit` returning to `NULL`, and no stale DMA mappings or page tables after repeated open/close cycles.
