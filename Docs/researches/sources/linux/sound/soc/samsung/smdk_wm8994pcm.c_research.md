# Research: sources/linux/sound/soc/samsung/smdk_wm8994pcm.c

## Purpose
This machine driver supports SMDK WM8994 audio over the Samsung PCM controller rather than I2S. It is focused on an 8 kHz primary PCM voice-style link.

## Important APIs/data structures
The single DAI link connects `samsung-pcm.0` to `wm8994-codec` AIF1. `smdk_wm8994_pcm_hw_params` configures WM8994 FLL1/sysclk and Samsung PCM clock source/divider. The card is `smdk_pcm`.

## Control flow
Probe assigns the device and registers the card. At `hw_params`, only 8 kHz is accepted; the driver selects 512fs, computes the MCLK frequency, switches WM8994 sysclk to FLL1, starts FLL1 from the 16.9344 MHz crystal, selects the Samsung PCM mux clock source at the same rate, and sets `S3C_PCM_SCLK_PER_FS`.

## Dependencies
Dependencies include ASoC, Samsung PCM public IDs from `pcm.h`, WM8994 codec APIs, and hard-coded component names for `samsung-pcm.0` and `wm8994-codec`.

## Integration points
The platform driver name is `samsung-smdk-pcm`. It integrates with `pcm.c` through `S3C_PCM_CLKSRC_MUX` and `S3C_PCM_SCLK_PER_FS` DAI callbacks.

## Risks
The driver accepts only 8 kHz, so general-purpose playback will fail. It is not OF-driven and relies on fixed component names and platform registration. It sets codec sysclk before starting the PLL; if codec behavior requires the PLL first, ordering would be worth validating.

## Test/build signals
Build requires `CONFIG_SND_SOC_SMDK_WM8994_PCM`, Samsung PCM, and WM8994 support. Runtime signals include successful card registration and an 8 kHz S16_LE PCM stream with correct Samsung PCM clocking.
