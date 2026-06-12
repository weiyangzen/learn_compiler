# Research: sources/linux/sound/soc/qcom/storm.c

## Purpose

`storm.c` is a small machine driver for Google Storm/IPQ806x audio. It connects one CPU DAI and one codec DAI from device tree and sets a CPU sysclk derived from the PCM bit clock.

## Important APIs/Data Structures

- `storm_ops_hw_params()` computes `sysclk = rate * bitwidth * 2 * STORM_SYSCLK_MULT` and programs the CPU DAI.
- `storm_dai_link` defines one `Primary` link with codec DAI name `HiFi`.
- `storm_parse_of()` resolves `cpu` and `codec` phandles from the card node.
- `storm_platform_probe()` parses `qcom,model`, fills the card, and registers it.

## Control Flow

Probe allocates a card, parses the model string, attaches the static DAI link, resolves DT phandles, and registers the card. At `hw_params`, the selected PCM rate and sample width determine the CPU DAI sysclk.

## Dependencies

The driver depends on ASoC card/link APIs, OF phandle parsing, PCM params helpers, and a DT node compatible with `google,storm-audio`.

## Integration Points

It is the board-level glue between an IPQ806x I2S CPU DAI and a simple codec such as MAX98357A that does not need a separate system clock.

## Risks

The driver assumes stereo when calculating bit clock (`* 2`). It requires both `cpu` and `codec` phandles and a codec DAI named `HiFi`. Unsupported PCM formats propagate through negative bit-width errors.

## Test/Build Signals

Signals include successful card-name parsing from `qcom,model`, card registration for `google,storm-audio`, and `snd_soc_dai_set_sysclk()` receiving the expected multiple of rate and bit width during playback setup.
