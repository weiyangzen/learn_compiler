# Research: sources/linux/sound/soc/cirrus/ep93xx-i2s.c

## Purpose
This file implements the Cirrus EP93xx I2S ASoC CPU DAI platform driver. It controls I2S clocks, MMIO registers, DAI format and hardware parameter programming, DMA data attachment, optional TX underflow recovery, suspend/resume, and registration of the DMAengine PCM platform.

## Important APIs and Data Structures
`struct ep93xx_i2s_info` stores the three clocks (`mclk`, `sclk`, `lrclk`), the mapped register base, and DMAengine DAI data for RX and TX. `ep93xx_i2s_dai` advertises symmetric stereo playback/capture from 8 kHz to 192 kHz with `SNDRV_PCM_FMTBIT_S32_LE`. The DAI ops are `ep93xx_i2s_dai_probe()`, `ep93xx_i2s_startup()`, `ep93xx_i2s_shutdown()`, `ep93xx_i2s_hw_params()`, `ep93xx_i2s_set_sysclk()`, and `ep93xx_i2s_set_dai_fmt()`.

Register helpers `ep93xx_i2s_write_reg()` and `ep93xx_i2s_read_reg()` wrap raw MMIO access. The platform driver matches `"cirrus,ep9301-i2s"` and is named `"ep93xx-i2s"`.

## Control Flow
Probe allocates `ep93xx_i2s_info`, maps the register resource, optionally requests an IRQ for the watchdog, obtains `mclk`, `sclk`, and `lrclk`, registers the ASoC component/DAI, and registers EP93xx DMAengine PCM support through `devm_ep93xx_pcm_platform_register()`. Remove releases the non-devm clocks.

Startup calls `ep93xx_i2s_enable()`, which enables the clocks and global I2S block when both FIFOs were previously disabled, then enables the selected TX or RX FIFO. If the watchdog is enabled for playback, it also enables TX empty/underflow interrupts. Shutdown disables the selected FIFO, disables watchdog IRQs for playback, and turns off the global block and clocks when both FIFOs are idle.

`set_dai_fmt` supports I2S, left-justified, and right-justified formats; CPU or codec clock provider modes; and four clock polarity combinations. It writes matching clock config to RX and TX and sets right-justify bits as needed. `hw_params` accepts 16, 24, or 32-bit parameter formats internally, writes TX or RX word length, derives SCLK and LRCLK rates from MCLK using fixed divisors, and programs the two derived clocks. The DAI currently advertises only S32_LE, so narrower formats are normally not selected through this DAI.

The watchdog interrupt disables TX FIFO, fills the TX FIFO with zero samples until full, then re-enables TX FIFO to recover from the documented underflow state-machine issue.

## Dependencies
The file depends on Linux clock APIs, platform MMIO resources, optional IRQ resources, OF matching, ALSA ASoC DAI/component APIs, DMAengine PCM types, and `ep93xx-pcm.h` for PCM platform registration. It includes `linux/soc/cirrus/ep93xx.h` for EP93xx platform definitions.

## Integration Points
Machine drivers connect to the `ep93xx-i2s` DAI and provide clocking/format setup through standard ASoC calls. DMAengine uses the DAI DMA data initialized in `ep93xx_i2s_dai_probe()`. Device tree uses compatible `"cirrus,ep9301-i2s"`. The companion `ep93xx-pcm.c` registers the PCM platform used by this DAI.

## Risks
The driver advertises only S32_LE while `hw_params` contains cases for 16 and 24-bit formats; changing advertised formats needs validation of FIFO and DMA behavior. Clock divisor selection is simple and may produce LRCLK rates based on available parent clock rates rather than exact requested rates. Watchdog IRQ handling busy-fills FIFO in interrupt context and assumes TX FIFO full status eventually asserts. Probe uses `clk_get()` and manual `clk_put()` rather than fully devm-managed clocks, so failure paths and remove ordering must stay correct.

## Test and Build Signals
Build signals include successful compilation with and without `CONFIG_SND_EP93XX_SOC_I2S_WATCHDOG`. Runtime signals are successful probe with MMIO, clocks, and optional IRQ, correct DAI registration, ALSA startup enabling clocks only once for simultaneous playback/capture, correct LRCLK/SCLK rates after `hw_params`, and underflow recovery interrupts not causing playback lockups.
