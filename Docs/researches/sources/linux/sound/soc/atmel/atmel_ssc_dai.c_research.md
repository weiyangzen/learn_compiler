# Research: sources/linux/sound/soc/atmel/atmel_ssc_dai.c

## Purpose
This file implements the Atmel SSC ASoC CPU DAI. It configures SSC clocks, frame formats, PDC/DMA stream parameters, IRQ dispatch, suspend/resume state, and exports allocation helpers for machine drivers.

## Important APIs and Data Structures
Static tables define PDC TX/RX register sets, SSC TX/RX masks, `ssc_dma_params[3][2]`, and `ssc_info[3]`. Important callbacks are `atmel_ssc_startup()`, `shutdown()`, `set_fmt()`, `set_clkdiv()`, `hw_params()`, `prepare()`, `trigger()`, `suspend()`, and `resume()`. Exported APIs are `atmel_ssc_set_audio()` and `atmel_ssc_put_audio()`.

## Control Flow
`atmel_ssc_set_audio()` requests an SSC device and registers the ASoC component plus either DMAEngine or PDC PCM backend. Startup enables the SSC clock, resets uninitialized hardware, installs rate constraints, assigns per-direction DMA params, and prevents duplicate direction use. `hw_params` computes dividers and SSC RCMR/RFMR/TCMR/TFMR values from DAI format, clock-provider mode, sample format, and channels, then requests IRQ and writes registers. The shared IRQ handler forwards PDC/end-buffer status to the PCM backend's `dma_intr_handler`.

## Dependencies
It depends on Atmel SSC core APIs, clocks, PDC register definitions, ALSA ASoC, and shared PCM definitions in `atmel-pcm.h` and `atmel_ssc_dai.h`.

## Integration Points
Machine drivers such as `atmel_wm8904.c` call `atmel_ssc_set_audio()` by SSC alias ID. The file chooses `atmel_pcm_dma_platform_register()` or `atmel_pcm_pdc_platform_register()` based on `ssc->pdata->use_dma`.

## Risks
The snapshot contains a duplicated `return ret;` in the rate rule. Only three SSC devices are represented. Shared static state means correct SSC IDs and direction masks are critical. Unsupported or inconsistent DAI clock-provider settings return errors during hw_params.

## Test and Build Signals
Build signals include exported helper resolution and successful PDC/DMA configurations. Runtime signals are valid SSC allocation, DAI registration, IRQ delivery, computed clock/frame registers, clean xrun handling through PCM backends, and suspend/resume restoring SSC registers.
