# Research: sources/linux/sound/soc/samsung/idma.c

## Purpose
This file implements the Samsung I2S internal DMA PCM component used for secondary I2S playback on hardware with IDMA support.

## Important APIs/data structures
`idma_hardware` constrains buffer and period sizes. `struct idma_ctrl` tracks per-substream state, DMA buffer address range, period position, callback, and token. Global `idma_info` stores the shared I2S register base and low-power TX buffer physical address. `idma_reg_addr_init` is exported for `i2s.c` to provide register and buffer addresses. The component implements PCM callbacks: open, close, trigger, pointer, mmap, hw_params, hw_free, prepare, pcm_new, and pcm_free.

## Control flow
The platform probe records the IRQ and registers the component. I2S DAI probe calls `idma_reg_addr_init`. PCM open allocates `idma_ctrl` and requests the I2S IRQ. `hw_params` enables IDMA mode in `I2SMOD`, configures AHB reload/interrupt masking, sets runtime buffer and period state, and installs the period callback. `prepare` stops IDMA and enqueues the initial transfer. Trigger starts/stops AHB DMA. The IRQ handler clears level interrupt, advances `I2SLVL0ADDR` modulo the buffer, and calls `snd_pcm_period_elapsed`.

## Dependencies
Dependencies include ASoC component PCM callbacks, I2S register definitions, MMIO, IRQs, DMA mask setup, `ioremap`, and the Samsung I2S driver providing valid register/address initialization.

## Integration points
The platform driver name is `samsung-idma`. `i2s.c` initializes IDMA only for variants with `QUIRK_SUPPORTS_IDMA`, usually tied to secondary DAI playback.

## Risks
The driver uses global state, so it assumes a single relevant IDMA hardware instance. It maps the DMA buffer with `ioremap` around a physical low-power address instead of normal allocation. IRQ handling relies on period size and buffer size alignment. `idma_close` calls `free_irq` before checking `prtd` for NULL.

## Test/build signals
Build requires Samsung I2S and IDMA object inclusion. Runtime signals include successful `samsung-idma` probe, secondary playback open, stable period interrupts, correct pointer progression, and no underruns or IRQ request failures.
