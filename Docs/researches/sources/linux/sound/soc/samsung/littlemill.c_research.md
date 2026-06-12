# Research: sources/linux/sound/soc/samsung/littlemill.c

## Purpose
This machine driver supports the Wolfson Littlemill board with WM8994, Samsung I2S, and a WM1250 baseband link. It manages WM8994 FLL/sysclk, baseband clock supply, DAPM routes, and headset jack detection.

## Important APIs/data structures
The driver defines static DAI links for a CPU audio path and a baseband codec-to-codec path, `littlemill_ops` for `hw_params`, card bias callbacks, `bbclk_ev` for DAPM supply clocking, DAPM controls/widgets/routes, and a global `littlemill_headset` jack.

## Control flow
Probe assigns the card device and registers the card. On PREPARE bias, the driver starts WM8994 FLL1 from 32.768 kHz MCLK2 and selects it as SYSCLK. On STANDBY post-bias, it switches back to MCLK2 and stops FLL1. `hw_params` updates the global sample rate and repeats FLL1/sysclk setup. `bbclk_ev` starts or stops FLL2 for the baseband AIF2 clock. Late probe sets AIF1/AIF2 clocks to MCLK2, creates the headset jack, and enables WM8958/WM8994 mic detection helpers.

## Dependencies
Dependencies include ASoC, DAPM, jack APIs, WM8994 codec helpers/constants, Samsung I2S fixed component names, and WM1250 component naming.

## Integration points
The platform driver name and module alias are `littlemill`. The CPU link references `samsung-i2s.0`, `wm8994-codec`, and `samsung-i2s.0`; the baseband link references `wm8994-aif2` and `wm1250-ev1`.

## Risks
`sample_rate` is global, so simultaneous cards or streams could interfere. The driver uses hard-coded component names and no OF parsing. DAPM event failures can leave FLLs or sysclk in unexpected states if a later operation fails.

## Test/build signals
Build requires `CONFIG_SND_SOC_LITTLEMILL`, Samsung I2S, WM8994 MFD/codec support. Runtime signals include card registration, FLL transitions during bias and playback, baseband clock DAPM events, and headset jack reporting.
