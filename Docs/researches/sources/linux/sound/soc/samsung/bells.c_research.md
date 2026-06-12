# Research: sources/linux/sound/soc/samsung/bells.c

## Purpose
This legacy machine driver supports Wolfson Bells boards with WM2200, WM5102, or WM5110 audio topologies. It connects Samsung I2S to a WM0010 DSP and then to codec, baseband, and optional sub-speaker paths.

## Important APIs/data structures
`struct bells_drvdata` stores sysclk and asyncclk rates for each card variant. `bells_cards` contains three static card definitions with variant-specific DAI link arrays. The key callbacks are `bells_set_bias_level`, `bells_set_bias_level_post`, and `bells_late_probe`, which manage codec FLLs and sysclk routing. DAI links use fixed component names for Samsung I2S, WM0010, WM2200/WM5102/WM5110, WM1250, and WM9081.

## Control flow
Probe indexes `bells_cards[pdev->id]`, assigns `dev`, and registers the selected card. Bias transition to PREPARE starts FLL1 and optionally FLL2; transition back to STANDBY stops them. Late probe retrieves runtime links by array index and configures SYSCLK, WM0010 clocking, OPCLK, ASYNCCLK, AIF clocks, and WM9081 MCLK where links are present.

## Dependencies
Dependencies include ASoC, DAPM, jack headers, WM5102/Arizona clock constants, WM9081 constants, Samsung I2S platform naming, and board registration that supplies a valid platform device ID.

## Integration points
The platform driver name is `bells`. Card selection is by `pdev->id`, not OF match. The CPU-DSP link uses `samsung-i2s.0` and `samsung-i2s.0` platform; subsequent links are codec-to-codec.

## Risks
The probe has no bounds check for `pdev->id`. Late probe compares `card->num_rtd` with DAI index constants, which is easy to misread and could skip or access links incorrectly if arrays change. Hard-coded device names limit portability and make probe ordering important.

## Test/build signals
Build requires `CONFIG_SND_SOC_BELLS` plus selected codec/MFD dependencies. Runtime signals are successful platform registration with a valid ID, FLL start/stop during bias transitions, and correct late-probe clock setup across the WM2200, WM5102, and WM5110 variants.
