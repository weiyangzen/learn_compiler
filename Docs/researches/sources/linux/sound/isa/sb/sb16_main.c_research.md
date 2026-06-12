# Research: sources/linux/sound/isa/sb/sb16_main.c

## Purpose
This file provides the reusable low-level PCM, interrupt, DMA-allocation, and hardware-configuration routines for 16-bit Sound Blaster DSP4 cards and clones. It is not the top-level card probe; `sb16.c` and related drivers call these exported routines after creating an `snd_sb` chip.

## Important APIs/data structures
- Exported functions: `snd_sb16dsp_pcm()`, `snd_sb16dsp_get_pcm_ops()`, `snd_sb16dsp_configure()`, and `snd_sb16dsp_interrupt()`.
- Playback and capture ops are `snd_sb16_playback_ops` and `snd_sb16_capture_ops`.
- `snd_sb16_dma_control` exposes the `16-bit DMA Allocation` card control with values `Auto`, `Playback`, and `Capture`.
- `chip->mode`, `chip->force_mode16`, `chip->locked_rate`, `chip->dma8`, and `chip->dma16` coordinate 8-bit/16-bit DMA direction ownership.

## Control flow
PCM open chooses an available DMA width and direction, preferring 16-bit DMA unless it is forced to the opposite direction or already in use. Prepare sets CSP state if present, programs sample rate, configures ISA DMA for playback or capture, and sends DSP4 auto-init transfer commands. Trigger starts and stops the appropriate DMA engine and maintains `SB_RATE_LOCK_PLAYBACK`/`SB_RATE_LOCK_CAPTURE` so full-duplex streams share one programmed sample rate. The interrupt handler reads the SB16 IRQ status mixer register, dispatches MPU-401 callbacks, reports elapsed PCM periods for active 8-bit and 16-bit streams, performs optional QSound updates, and acknowledges the matching DSP interrupt source.

## Dependencies
The file depends on `snd_sbdsp_command()`, `snd_sb_ack_8bit()`, `snd_sb_ack_16bit()`, mixer reads/writes, ISA DMA helpers, ALSA PCM/control/info APIs, and optional CSP operations from `sb16_csp.c`. It expects `struct snd_sb` state from `sb_common.c`.

## Integration points
Card-level drivers call `snd_sb16dsp_configure()` for non-PnP SB16 register setup, `snd_sb16dsp_pcm()` to create the ALSA PCM device, and register `snd_sb16dsp_interrupt()` as the IRQ handler. Other drivers can reuse the PCM ops via `snd_sb16dsp_get_pcm_ops()`. The control created by `snd_sb16dsp_pcm()` lets users avoid known full-duplex DMA allocation bugs.

## Risks
SB16 duplex behavior is constrained by separate 8-bit and 16-bit DMA channels, and the comments document hardware bugs when switching capture between 8-bit and 16-bit DMA. `chip->mode` encodes both stream state and DMA width, so incorrect bit transitions can misroute interrupts or pointers. Rate locking can reject or constrain stream rates while the opposite direction is active. CSP integration mutates supported formats dynamically.

## Test/build signals
Build success requires ALSA PCM/control and ISA DMA support. Runtime signals include creation of an `SB16 DSP` PCM device, optional `16-bit DMA Allocation` control when separate DMA channels exist, correct period interrupts for both streams, and successful non-PnP read-back from `SB_DSP4_IRQSETUP`, `SB_DSP4_DMASETUP`, and `SB_DSP4_MPUSETUP`.
