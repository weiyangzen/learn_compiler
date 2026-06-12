# Research: sources/linux/sound/soc/samsung/smdk_wm8994.c

## Purpose
This machine driver supports SMDK boards with a WM8994 codec connected to Samsung I2S primary and secondary FIFO playback paths.

## Important APIs/data structures
Two DAI links are defined: `WM8994 AIF1` on `samsung-i2s.0` and `Sec_FIFO TX` on `samsung-i2s-sec`. `smdk_hw_params` configures WM8994 FLL1 and SYSCLK from a 16.934 MHz MCLK. `smdk_wm8994_init_paiftx` disables unused DAPM pins on the codec.

## Control flow
Probe assigns `card->dev`, optionally parses `samsung,i2s-controller` into the primary link CPU/platform OF nodes, and registers the card. At stream setup, `hw_params` computes `pll_out` based on sample width/rate, starts WM8994 FLL1 from MCLK1, and switches codec sysclk to FLL1. Link init disables unused outputs and inputs.

## Dependencies
Dependencies include ASoC, OF, WM8994 codec APIs, Samsung I2S primary and secondary component names, and a board-specific 16.934 MHz crystal.

## Integration points
The OF compatible is `samsung,smdk-wm8994`, and the platform driver name is `smdk-audio-wm8994`. Legacy non-OF operation uses hard-coded component names.

## Risks
Only the primary link's OF CPU/platform nodes are updated; the secondary link remains hard-coded. The parsed OF node is not released in the driver. The MCLK constant is `16934000`, while the related PCM machine driver uses `16934400`, which may be intentional board variation or a precision risk.

## Test/build signals
Build requires `CONFIG_SND_SOC_SAMSUNG_SMDK_WM8994`, Samsung I2S, MFD_WM8994, and WM8994 codec support. Runtime signals include card registration, successful FLL1 setup, primary playback/capture, and secondary FIFO playback.
