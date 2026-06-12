# Research: sources/linux/sound/soc/ux500/ux500_pcm.c

## Purpose

`ux500_pcm.c` registers a dmaengine PCM platform for Ux500 MSP audio and customizes DMA slave configuration for the MSP data register. It is a thin bridge between ALSA SoC PCM streams and the generic dmaengine PCM framework.

## Important APIs/Data Structures

- Period and buffer limits are defined locally: 128-byte minimum periods, up to `64 * PAGE_SIZE` period bytes, 2-48 periods, and up to `2048 * PAGE_SIZE` buffers.
- `ux500_pcm_prepare_slave_config()` fills `struct dma_slave_config` using ALSA hw_params and DAI DMA metadata.
- `ux500_dmaengine_of_pcm_config` points `.prepare_slave_config` at the custom helper.
- `ux500_pcm_register_platform()` and `ux500_pcm_unregister_platform()` are exported for the MSP DAI platform driver.

## Control Flow

Registration calls `snd_dmaengine_pcm_register()` with the custom config. During hw_params, the generic dmaengine PCM layer calls `ux500_pcm_prepare_slave_config()`. That helper gets the CPU DAI's DMA data, converts hw_params to a base DMA slave config, sets maxburst to 4, sets both source and destination bus width to 2 bytes, and assigns either `dst_addr` for playback or `src_addr` for capture. Unregistration delegates to `snd_dmaengine_pcm_unregister()`.

## Dependencies

The file depends on ALSA PCM/SoC, `sound/dmaengine_pcm.h`, Linux DMA engine types, and DAI DMA data initialized by `ux500_msp_dai_of_probe()`. It includes `ux500_msp_i2s.h` and `ux500_pcm.h`.

## Integration Points

`ux500_msp_dai.c` calls register/unregister around component lifetime. The MSP DAI probe sets DMA address and maxburst metadata using `snd_soc_dai_init_dma_data()`, and this file consumes that address to configure DMA transfers to/from the MSP data register.

## Risks

The helper assumes `snd_soc_dai_get_dma_data()` returns non-NULL metadata with a valid `addr`; missing DAI probe initialization would crash or misconfigure DMA. Bus width is fixed to 2 bytes even when higher-level formats appear wider, reflecting MSP slot behavior but requiring consistency with the DAI setup. Period/buffer constants are not installed in an explicit hardware structure here, relying on generic dmaengine constraints.

## Test/Build Signals

Build requires `SND_SOC_GENERIC_DMAENGINE_PCM` and successful export/use of register/unregister symbols. Runtime signals include dmaengine PCM registration at MSP probe, valid DMA slave configs for playback and capture, and working transfers with the MSP data-register address and maxburst values.
