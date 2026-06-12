# Research: sources/linux/sound/soc/samsung/arndale.c

## Purpose
This machine driver supports Arndale boards with either RT5631/ALC5631 or WM1811/WM8994-compatible codec hardware connected to Samsung I2S.

## Important APIs/data structures
The file defines two `snd_soc_card` instances, `arndale_rt5631` and `arndale_wm1811`, each with one DAI link. `arndale_rt5631_hw_params` configures Samsung I2S clock output and codec sysclk. `arndale_wm1811_hw_params` computes a sample-rate-dependent RCLK and sets WM8994 MCLK1 sysclk.

## Control flow
The OF match table selects the card template by compatible string. Probe stores the device on the selected card, parses `samsung,audio-cpu` and `samsung,audio-codec` phandles into the DAI link, mirrors the CPU node into the platform if needed, and registers the card. Remove releases parsed OF nodes. Runtime `hw_params` applies codec/CPU clocking for the selected link.

## Dependencies
Dependencies include ASoC, OF, platform devices, Samsung I2S public clock IDs from `i2s.h`, RT5631 codec naming, and WM8994 clock constants from `wm8994.h`.

## Integration points
Compatible strings are `samsung,arndale-rt5631`, `samsung,arndale-alc5631`, and `samsung,arndale-wm1811`. The driver integrates through DT phandles instead of hard-coded CPU device names.

## Risks
The card and DAI link structures are static and mutated with OF nodes during probe. WM1811 clock setup intentionally adds one Hz to match Exynos EPLL rounding behavior; changing this could break rate selection. Cleanup depends on `platform_get_drvdata` returning the card registered by ASoC.

## Test/build signals
Build requires `CONFIG_SND_SOC_ARNDALE`, Samsung I2S, RT5631 and/or WM8994 codec support. Runtime signals are successful card registration, valid phandle parsing, and audio playback with correct codec sysclk selection at common sample rates.
