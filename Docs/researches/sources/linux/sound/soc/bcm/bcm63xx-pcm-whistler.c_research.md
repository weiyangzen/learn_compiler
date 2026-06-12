# Research: sources/linux/sound/soc/bcm/bcm63xx-pcm-whistler.c

## Purpose
This file implements the ASoC PCM platform component for Broadcom BCM63xx Whistler I2S audio. It owns ALSA PCM buffer constraints, hardware parameter setup, trigger handling, DMA descriptor programming, pointer reporting, IRQ servicing, and component registration for the I2S DMA path.

## Important APIs and Data Structures
The key ALSA integration object is `bcm63xx_soc_platform`, a `struct snd_soc_component_driver` with `.open`, `.close`, `.hw_params`, `.hw_free`, `.prepare`, `.trigger`, `.pointer`, and `.pcm_new` callbacks. `bcm63xx_pcm_hardware` advertises only `SNDRV_PCM_FMTBIT_S32_LE`, interleaved mmap-capable audio, 32-byte step constraints, a maximum 128 KiB buffer, and descriptor-count limits tied to `PAGE_SIZE / sizeof(struct i2s_dma_desc)`.

`struct i2s_dma_desc` tracks the current programmed DMA area, DMA address, and period length. It is allocated during `bcm63xx_pcm_hw_params()` and stored as CPU DAI DMA data. `struct bcm63xx_runtime_data` is allocated in `bcm63xx_pcm_open()` as `runtime->private_data` and records current and next DMA addresses for `bcm63xx_pcm_pointer()`.

The public entry points are `bcm63xx_soc_platform_probe()` and `bcm63xx_soc_platform_remove()`, intended to be called by the sibling BCM63xx I2S driver. Probe requests the platform IRQ and registers this PCM component.

## Control Flow
Open installs `bcm63xx_pcm_hardware`, enforces period and buffer byte alignment to 32 bytes, requires integer periods, then allocates runtime-private state. `hw_params` creates the DMA descriptor; `prepare` binds it to the ALSA runtime DMA buffer and writes the initial period length and DMA address into TX or RX descriptor input FIFO registers.

`bcm63xx_pcm_trigger()` maps ALSA trigger commands to I2S register updates. Playback start enables TX descriptor-off interrupts and TX engine bits; playback stop, suspend, and pause push clear TX IRQ enable and disable TX. Capture does the analogous RX descriptor-off interrupt and RX engine programming.

`i2s_dma_isr()` handles both RX and TX interrupt status. For each active direction it drains descriptor-off FIFO entries, records `dma_addr_next`, computes input FIFO space, advances and wraps the software descriptor address by one period, writes fresh descriptor length/address pairs into hardware, calls `snd_pcm_period_elapsed()`, and clears the interrupt status by updating the IRQ control register.

`pcm_new` configures DMA for the card device, coerces a 32-bit coherent mask, caches playback/capture substream pointers inside `struct bcm_i2s_priv`, and sets a fixed write-combined DMA buffer for all streams.

## Dependencies
The file depends on Linux DMA mapping, IRQ, regmap, device tree DMA configuration, and ALSA SoC PCM APIs. It includes `bcm63xx-i2s.h` for register offsets, masks, `I2S_DESC_FIFO_DEPTH`, and `struct bcm_i2s_priv`. Runtime device data on the CPU DAI device must be a populated `bcm_i2s_priv` with `regmap_i2s` and substream fields.

## Integration Points
The component is registered through `devm_snd_soc_register_component()` with no DAIs, so it supplies the PCM platform side for DAIs registered elsewhere. It uses `snd_soc_dai_set_dma_data()` and `snd_soc_dai_get_dma_data()` on the CPU DAI to pass the per-stream descriptor between callbacks and IRQ context. The IRQ handler uses `i2s_priv->play_substream` and `i2s_priv->capture_substream`, which are populated in `bcm63xx_soc_pcm_new()`.

## Risks
The IRQ handler assumes substream pointers and runtime-private data are valid whenever status bits are set; a stale hardware interrupt during close or before `pcm_new` state is established would be risky. Descriptor and pointer arithmetic uses `dma_addr_t` differences against `runtime->dma_addr`, so wrap behavior depends on hardware reporting addresses within the allocated buffer. `hw_params` allocates with `GFP_NOWAIT`; transient memory pressure can fail stream setup. Only S32_LE is supported, so machine drivers must not advertise broader formats through this PCM path.

## Test and Build Signals
Build coverage comes from compiling the BCM63xx I2S platform that calls `bcm63xx_soc_platform_probe()`, with `bcm63xx-i2s.h` available. Runtime signals are successful IRQ registration named `i2s_dma`, successful component registration, ALSA open/hw_params/prepare/trigger sequences, period interrupts causing `snd_pcm_period_elapsed()`, and sane `aplay`/`arecord` pointer movement without underrun, overrun, or DMA mapping errors.
