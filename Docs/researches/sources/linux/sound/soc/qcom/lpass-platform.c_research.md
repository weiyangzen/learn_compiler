# Research: sources/linux/sound/soc/qcom/lpass-platform.c

## Purpose

This file implements the shared Qualcomm LPASS ASoC PCM platform component. It manages PCM open/close, hardware parameter programming, DMA buffer setup, trigger state changes, period pointer reporting, IRQ handling, codec-DMA low-power memory buffers, suspend/resume regcache handling, and component registration for LPASS CPU drivers.

## Important APIs/data structures

- `lpass_platform_pcm_hardware`, `lpass_platform_rxtx_hardware`, and `lpass_platform_va_hardware` define ALSA hardware constraints and DMA buffer sizes for normal, RXTX codec DMA, and VA codec DMA streams.
- DMA field allocation helpers create `struct lpaif_dmactl` regmap field groups for conventional RDMA/WRDMA, HDMI RDMA, RXTX codec DMA, and VA codec DMA.
- `lpass_platform_pcmops_open()` allocates `struct lpass_pcm_data`, calls the variant DMA allocator, selects the right regmap/substream array by DAI id, and applies hardware constraints.
- `__lpass_get_dmactl_handle()`, `__lpass_get_id()`, and `__lpass_get_regmap_handle()` are internal dispatch helpers for MI2S, DP, RXTX codec DMA, and VA codec DMA.
- `lpass_platform_pcmops_hw_params()`, `prepare()`, `trigger()`, `pointer()`, `mmap()`, `copy()`, and `pcm_new()` implement the ALSA component operations.
- IRQ handlers `lpass_platform_lpaif_irq()`, `lpass_platform_hdmiif_irq()`, `lpass_platform_rxtxif_irq()`, and `lpass_platform_vaif_irq()` dispatch to `lpass_dma_interrupt_handler()`.
- `asoc_qcom_lpass_platform_register()` is the exported registration entry point used by LPASS CPU platform probe code.

## Control flow

Registration first disables IRQs, requests the relevant platform IRQs, allocates regmap fields, optionally initializes codec DMA and HDMI support, then registers the component. On PCM open, a stream gets a DMA channel and is stored in the matching substream array. `hw_params()` configures burst, FIFO watermark, interface, and words-per-sample count based on DAI id, bit width, and channels. `prepare()` writes base, buffer, period, and enable values. `trigger(START)` enables DMA and IRQ bits; `trigger(STOP)` disables DMA and updates IRQ masks. IRQ handlers read status registers, locate active substreams by channel, clear period/xrun/error bits, and notify ALSA or stop the stream.

## Dependencies

The file depends on ALSA SoC component/PCM APIs, Linux regmap/regmap-field APIs, platform IRQ APIs, DMA buffer helpers, memory remapping, and the LPASS register macros in `lpass-lpaif-reg.h`. It relies on `struct lpass_data` and `struct lpass_variant` from `lpass.h`, including variant DMA allocation hooks and map pointers initialized by CPU-side probe code.

## Integration points

LPASS SoC drivers call `asoc_qcom_lpass_platform_register()` after setting up `lpass_data`, regmaps, and variant data. DAI ids from dt-bindings decide whether a stream uses normal LPAIF, HDMI/DP, RXTX codec DMA, or VA codec DMA. The component ops are consumed by ASoC runtime links created by machine drivers. Suspend/resume coordinates with regmap caching for LPAIF and HDMI maps.

## Risks

The DAI id switch in `hw_params()` contains `LPASS_CDC_DMA_VA_TX0 ... LPASS_CDC_DMA_VA_TX0`, which only matches one VA TX id; this may be intentional for enabled DAIs but is a narrow range compared with other VA switches. STOP handling for RXTX and VA writes `val_irqen = LPAIF_IRQ_ALL(ch)` rather than zero after disabling dynamic clock, which looks different from MI2S/DP stop behavior and should be validated against hardware intent. `__lpass_get_id()` does not initialize `id` for unknown DAI ids, relying on callers' switches. Codec DMA buffer remapping via `memremap()` is not checked for failure before returning success. Channel indexing must align with variant start offsets and substream array sizes.

## Test/build signals

Compile coverage requires all DAI id ranges and variant fields to match `lpass.h`. Runtime signals include successful PCM open/close, correct `hw_params` acceptance for 16/24/32-bit and supported channels, period interrupts reaching `snd_pcm_period_elapsed()`, xrun/error paths stopping streams, and clean probe logs for IRQ requests and regmap-field allocation. Suspend/resume should not report regcache sync failures.
