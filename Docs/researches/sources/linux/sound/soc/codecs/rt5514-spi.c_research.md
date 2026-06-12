# Research: sources/linux/sound/soc/codecs/rt5514-spi.c

## Purpose

`rt5514-spi.c` is the SPI-side companion driver for RT5514 DSP features. It registers a capture-only ASoC component/DAI for streaming voice data from the DSP circular buffer, services DSP IRQs, and exports burst SPI read/write helpers used by `rt5514.c` for firmware loading and calibration reads.

## Important APIs and Data Structures

`struct rt5514_dsp` tracks the device, delayed copy work, DMA mutex, active PCM substream, DSP buffer base/limit/read pointer, total buffer size, copied size, and current DMA offset. `rt5514_spi_pcm_hardware` advertises one-channel, 16 kHz, S16_LE capture with eight periods and vmalloc-backed PCM memory. `rt5514_spi_dai` registers DAI `rt5514-dsp-cpu-dai`.

The exported APIs are `rt5514_spi_burst_read()` and `rt5514_spi_burst_write()`. Both use the global `rt5514_spi` device pointer and 8-byte word byte swapping around the RT5514 burst protocol. The component callbacks implement `open`, `hw_params`, `hw_free`, `pointer`, and `pcm_new`.

## Control Flow

SPI probe stores the global SPI device and registers the ASoC component and DAI. Component probe allocates `rt5514_dsp`, initializes the mutex and delayed work, and requests a rising-edge threaded IRQ if the SPI device provides one.

When the DSP IRQ fires, `rt5514_schedule_copy()` reads DSP voice-buffer base, limit, and write pointer registers over SPI, aligns the read pointer, calculates buffer size, and schedules copy work. `rt5514_spi_copy_work()` locks the DMA state, checks the active substream, waits until a period is available, copies one period from the DSP circular buffer into the ALSA runtime DMA area, handles wraparound, advances offsets, reports `snd_pcm_period_elapsed()`, and reschedules itself every 5 jiffies.

Power management enables IRQ wake during suspend when the device may wake the system. Resume disables IRQ wake and, if capture is active and IRQ status is set, reschedules buffer copying.

## Dependencies

The driver depends on SPI core APIs, ASoC component/DAI/PCM callbacks, ALSA PCM helpers, delayed work, mutexes, threaded IRQs, wakeup support, vmalloc PCM buffers, and `rt5514-spi.h` for buffer addresses and SPI command values. `rt5514.c` depends on the exported burst helpers when `CONFIG_SND_SOC_RT5514_SPI` is enabled.

## Integration Points

The SPI component exposes DAI `rt5514-dsp-cpu-dai` with stream `DSP Capture`. `rt5514.c` calls the exported burst functions to load DSP firmware images and read PLL3 calibration data. Device-tree matching uses compatible `realtek,rt5514`; the SPI driver name is `rt5514`.

## Risks

The global `rt5514_spi` pointer assumes a single RT5514 SPI instance and is also used by exported helpers without an explicit device argument. Burst read documentation says it returns true on success, but the function returns `int` and returns `false` on SPI error, which is zero and can be misread by callers. `rt5514_spi_burst_write()` ignores `spi_write()` return values inside the loop and always returns zero after allocation succeeds. Copy work assumes DSP buffer register reads succeed and that lengths are multiples compatible with the 8-byte byte-swapping loop.

## Test and Build Signals

Build coverage requires SPI, ASoC, PCM, IRQ, PM sleep, and `CONFIG_SND_SOC_RT5514_SPI` for consumers of the exported helpers. Runtime signals include SPI component registration, successful IRQ request, `rt5514-dsp-cpu-dai` capture availability, valid DSP buffer base/limit/write-pointer reads, period-elapsed callbacks during 16 kHz capture, successful firmware burst writes from `rt5514.c`, and suspend/resume wake behavior.
