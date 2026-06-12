# Research: sources/linux/sound/soc/tegra/tegra_wm8962.c

## Purpose
This file defines the Tegra machine driver for boards using the WM8962 codec. It provides codec-specific MCLK selection, card/DAI-link templates, codec-assisted mic detection, and common Tegra jack/DAPM integration.

## Important APIs/data structures
The key callbacks are `tegra_wm8962_mclk_rate()`, `tegra_wm8962_init()`, and `tegra_wm8962_remove()`. `tegra_wm8962_dai` connects the CPU DAI to codec DAI `wm8962` using I2S, normal bit/frame polarity, and codec bit/frame consumer mode. `snd_soc_tegra_wm8962` is the card template, and `tegra_wm8962_data` enables common Tegra widgets, controls, sound ops, mic jack, and headphone jack support.

## Control flow
Shared Tegra machine probe performs DT phandle parsing, clock setup, and card registration. During runtime DAI init, `tegra_wm8962_init()` calls `tegra_asoc_machine_init()`, creates a mic jack if no external mic-detect GPIO is present, registers the jack with `wm8962_mic_detect()`, and force-enables `MICBIAS`. Card remove disables codec mic detection. The MCLK helper chooses 12.288 MHz for 8 kHz-family rates, 11.2896 MHz for 44.1 kHz-family rates, and 12 MHz as a fallback.

## Dependencies
The driver depends on the WM8962 codec API, ASoC card/jack/DAPM APIs, OF platform matching, and common Tegra machine helpers.

## Integration points
The compatible string is `nvidia,tegra-audio-wm8962`. DT provides codec and I2S controller phandles and optional jack GPIOs. Common Tegra machine `hw_params()` uses this file's MCLK callback when programming PLLA/PLLA_OUT0 and codec sysclk.

## Risks
Unsupported or unusual rates fall back to 12 MHz, which may not satisfy all codec clocking modes. Mic detection depends on either external GPIO handling in common code or codec-side WM8962 detection, so mixed DT descriptions must be consistent. `MICBIAS` is force-enabled.

## Test/build signals
Build requires the WM8962 codec header and common Tegra machine helpers. Runtime signals include common probe errors and mic jack creation failures. Tests should verify MCLK selection for 44.1/48 kHz families, jack detection with and without external mic GPIO, DAPM routing, and card removal cleanup.
