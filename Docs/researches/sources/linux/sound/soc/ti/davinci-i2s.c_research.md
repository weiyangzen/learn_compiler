# Research: sources/linux/sound/soc/ti/davinci-i2s.c

## Purpose
This file implements the DaVinci ASP/McBSP-style I2S CPU DAI driver. It programs legacy serial-port registers for DSP_A/DSP_B/I2S-like formats, TDM slotting, clock generation, DMA addresses, and ASoC DAI registration.

## Important APIs/data structures
`struct davinci_mcbsp_dev` holds MMIO base, DMA data/request IDs, clocks, DAI format, clock divider, mode, TDM settings, and framing-bit options. DAI callbacks include `davinci_i2s_set_dai_fmt()`, `davinci_i2s_dai_set_clkdiv()`, `davinci_i2s_set_tdm_slot()`, `davinci_i2s_hw_params()`, `davinci_i2s_prepare()`, `davinci_i2s_trigger()`, and `davinci_i2s_shutdown()`. Register macros cover SPCR, RCR, XCR, SRGR, and PCR fields.

## Control flow
Probe maps the `mpu` MMIO resource, allocates state, reads optional T1 framing booleans, sets TX/RX DMA addresses and filter data or platform DMA IDs, gets functional and optional external clocks, enables clocks, registers the component/DAI, and registers the eDMA PCM platform. Format setup programs clock provider/consumer mode, DSP mode, inversion, and sample-rate generator defaults. `hw_params()` selects word length and SRGR/RCR/XCR programming based on master mode, TDM settings, channels, format, and optional channel-combine behavior. Prepare resets the port and starts sample-rate generation when required. Trigger starts or stops TX/RX reset bits and frame sync.

## Dependencies
The driver depends on ASoC, dmaengine PCM metadata, eDMA PCM registration, platform resources, clocks, OF properties, and `davinci-i2s.h` for divider IDs.

## Integration points
Kconfig `SND_SOC_DAVINCI_ASP` builds this file and selects the TI eDMA PCM helper. Machine drivers connect it to codecs via DAI format and clock settings. Device tree compatible `ti,da850-mcbsp` binds the platform driver named `davinci-mcbsp`.

## Risks
The hardware is not true I2S; I2S mode is emulated through DSP_A with inverted frame sync and can fail with codecs that have non-contiguous channels. TDM requires full TX/RX masks. Some clock calculations use integer arithmetic and caller-provided dividers. The DAI driver has a duplicated `channels_min` initializer in playback.

## Test/build signals
Build signals include successful linkage with `edma_pcm_platform_register()`. Runtime signals include missing resources, missing DMA, clock errors, invalid TDM masks, unsupported formats, and PCM register success. Hardware tests should cover codec-master and CPU-master modes, S16/S24/S32, TDM, pause/resume triggers, and capture/playback symmetry.
