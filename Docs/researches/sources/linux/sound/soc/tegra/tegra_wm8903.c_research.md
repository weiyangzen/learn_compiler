# Research: sources/linux/sound/soc/tegra/tegra_wm8903.c

## Purpose
This file defines the Tegra machine driver for boards using the Wolfson WM8903 codec. It supplies a WM8903-specific card template, MCLK policy, mic-detection setup, and legacy headphone-detect GPIO polarity quirk while delegating common work to `tegra_asoc_machine_probe()`.

## Important APIs/data structures
The key callbacks are `tegra_wm8903_mclk_rate()`, `tegra_wm8903_init()`, and `tegra_wm8903_remove()`. `tegra_wm8903_dai` describes an I2S DAI link to codec DAI `wm8903-hifi`. `snd_soc_tegra_wm8903` is the card template. Two `tegra_asoc_data` instances distinguish legacy active-low GPIO handling from normal behavior.

## Control flow
Platform probe is the shared Tegra machine probe. During DAI init, the driver optionally inverts headphone-detect GPIO handling for legacy DTs, calls the common Tegra jack/DAPM setup, creates a codec-assisted mic jack if no external mic-detect GPIO exists, enables WM8903 mic detect, and force-enables `MICBIAS`. Remove disables WM8903 mic detection. The MCLK helper returns 128x sample rate for 64/88.2/96 kHz, otherwise 256x, and doubles until at least 6 MHz.

## Dependencies
The file depends on the WM8903 codec driver API `wm8903_mic_detect()`, ASoC jack/DAPM APIs, OF match data, GPIO descriptor polarity queries, and `tegra_asoc_machine.h`.

## Integration points
Compatible strings map several legacy boards and generic `nvidia,tegra-audio-wm8903` to the correct `tegra_asoc_data`. Device tree supplies `nvidia,audio-codec`, `nvidia,i2s-controller`, routing, model, and optional `nvidia,headset`.

## Risks
Legacy GPIO polarity correction is compatibility-sensitive and can invert detection incorrectly if a DT is mislabeled. Codec mic-detect fallback only runs when the external mic GPIO is absent. `MICBIAS` is force-enabled, which may increase power usage but supports detection.

## Test/build signals
Build requires WM8903 codec headers and the common Tegra machine helper exports. Runtime signals include common probe failures, mic jack creation failures, and WM8903 detection behavior. Tests should cover legacy and non-legacy compatibles, headset property behavior, suspend/resume, jack insertion/removal, and MCLK rates across sample families.
