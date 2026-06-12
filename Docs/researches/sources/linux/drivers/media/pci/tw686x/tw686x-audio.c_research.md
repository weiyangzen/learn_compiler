# Research: sources/linux/drivers/media/pci/tw686x/tw686x-audio.c

## Purpose
`tw686x-audio.c` implements ALSA PCM capture support for TW686x devices. It creates capture substreams per hardware channel, programs global audio rate/period registers, manages ping-pong DMA buffers, handles audio DMA interrupts, and tears audio down during device removal.

## Important APIs/data structures
Public functions are `tw686x_audio_init()`, `tw686x_audio_free()`, and `tw686x_audio_irq()`. ALSA callbacks are `tw686x_pcm_open()`, `tw686x_pcm_close()`, `tw686x_pcm_prepare()`, `tw686x_pcm_trigger()`, and `tw686x_pcm_pointer()`, collected in `tw686x_pcm_ops`. Important state comes from `struct tw686x_dev`, `struct tw686x_audio_channel`, `struct tw686x_audio_buf`, and `struct tw686x_dma_desc` declared in `tw686x.h`. `tw686x_capture_hw` constrains capture to mono S16_LE at 8 kHz to 48 kHz with fixed period bounds.

## Control flow
Audio init enables external audio, creates an ALSA card, initializes each channel lock/state, optionally allocates coherent ping-pong DMA buffers for memcpy mode, creates PCM capture substreams, allocates managed ALSA buffers, and registers the sound card. PCM prepare validates that global audio rate and period size are not changed while any audio channel is active, disables the channel, programs `AUDIO_CONTROL2` for sample rate and `AUDIO_CONTROL1` for period size, builds the per-period circular buffer list, selects initial P/B buffers, and writes ADMA addresses for direct DMA mode. Trigger start marks audio enabled, enables the DMA channel through core helpers, and arms the shared delay timer; trigger stop disables the channel and clears current buffers. IRQ handling selects P or B from `PB_STATUS`, rotates the next buffer, copies from coherent DMA memory in memcpy mode or updates ADMA addresses in direct mode, advances the ALSA pointer, and calls `snd_pcm_period_elapsed()`.

## Dependencies
The file depends on ALSA core/PCM APIs, PCI device memory for DMA allocation, TW686x core register helpers, DMA channel enable/disable helpers, the shared DMA delay timer, and register definitions in `tw686x-regs.h`. It includes `tw686x.h`, so structures and `max_channels()` come from the broader driver.

## Integration points
Core probe calls `tw686x_audio_init()` after video initialization and may continue even if audio registration fails. Core IRQ dispatch calls `tw686x_audio_irq()` with audio request bits and ping-pong status. Removal/error paths call `tw686x_audio_free()`, which disables audio DMA bits and frees the ALSA card. ALSA userspace interacts through standard PCM capture devices named per virtual channel.

## Risks
Audio sample rate and period size are global across channels, so `prepare` returns `-EBUSY` when a different configuration is requested during active capture. `dev->audio_enabled` is a single flag rather than a per-channel active count, so multi-channel trigger sequencing must be considered carefully. IRQ handling assumes both current ping-pong buffers are valid and silently skips otherwise. In direct DMA mode, register updates happen on period rotation; in memcpy mode, coherent intermediate buffers add copy overhead. Cleanup through `snd_card_free()` must pair with any coherent DMA allocations.

## Test/build signals
Build signals include successful linkage with ALSA PCM and TW686x core symbols. Runtime validation includes sound-card registration, one capture substream per `max_channels(dev)`, successful `arecord`-style capture at supported rates, period interrupts advancing pointers without underruns, `-EBUSY` on incompatible concurrent parameters, and clean removal with DMA channels disabled.
