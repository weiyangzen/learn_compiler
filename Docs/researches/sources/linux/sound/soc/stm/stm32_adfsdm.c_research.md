# Research: sources/linux/sound/soc/stm/stm32_adfsdm.c

## Purpose
`stm32_adfsdm.c` bridges the STM32 DFSDM IIO ADC path into an ASoC capture DAI and PCM platform. It captures digital microphone samples through IIO callbacks, copies them into the ALSA ring buffer, and exposes a mono S16/S32 capture interface.

## Important APIs/Data Structures
- `struct stm32_adfsdm_priv` stores the DAI driver, active substream, IIO channel/callback buffer, PCM buffer pointer/position, active flag, and mutex.
- `stm32_adfsdm_dai_ops` provides shutdown, prepare, and set_sysclk.
- `stm32_adfsdm_soc_platform` provides PCM `.open`, `.close`, `.hw_params`, `.trigger`, `.pointer`, and `.pcm_new`.
- `stm32_afsdm_pcm_cb()` is the IIO-to-ALSA data callback; `stm32_memcpy_32to16()` converts 32-bit source samples to 16-bit PCM.

## Control Flow
Probe registers the DAI component, acquires all IIO channels, creates an IIO callback buffer with a dummy callback, registers cleanup, manually initializes a second ASoC component for PCM ops, and enables runtime PM. PCM open installs hardware constraints and records the substream. `hw_params` stores the DMA area and sets the IIO buffer watermark to ALSA period size. DAI prepare stops any active IIO callback, writes sample rate to IIO, and restarts callbacks. PCM trigger start registers the optimized DFSDM buffer callback and resets the position; stop/suspend releases that callback. The callback copies incoming data into the ring buffer with wrap handling and calls `snd_pcm_period_elapsed()` on period crossings.

## Dependencies
The driver depends on ASoC, ALSA PCM, IIO consumer APIs, STM32 DFSDM ADC helper APIs, IIO callback buffers, runtime PM, and a device tree compatible `st,stm32h7-dfsdm-dai`.

## Integration Points
The capture DAI can be linked to `SND_SOC_DMIC` through machine drivers. It relies on the IIO DFSDM ADC driver for sampling frequency, SPI clock extension info, and DMA-backed buffer callbacks. The PCM component uses managed ALSA buffers sized from `DFSDM_MAX_PERIODS` and `DFSDM_MAX_PERIOD_SIZE`.

## Risks
The 32-to-16 conversion assumes source layout and drops alternate 16-bit halves. Period elapsed detection mixes byte and source-size units and should be validated for both S16 and S32. Probe uses manual `snd_soc_component_initialize()`/`snd_soc_add_component()` for the PCM platform, so remove must unregister explicitly. The IIO active state is mutex-protected in DAI paths but data callback position updates are not separately locked.

## Test/Build Signals
Build with `CONFIG_SND_SOC_STM32_DFSDM` and `CONFIG_STM32_DFSDM_ADC`. Runtime tests should cover 8 kHz to 192 kHz mono capture, S16 and S32 formats, period watermark behavior, trigger start/stop, sysclk propagation to IIO `spi_clk_freq`, and clean IIO callback release on shutdown/remove.
