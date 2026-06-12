# Research: sources/linux/sound/soc/tegra/tegra_asoc_machine.c

## Purpose
This file is the shared Tegra ASoC machine-driver implementation for many older board-level audio cards. It provides common GPIO-controlled DAPM widgets, jack detection, MCLK programming, OF phandle parsing, card registration, and per-codec card descriptors.

## Important APIs/data structures
The exported APIs are `tegra_asoc_machine_init()` and `tegra_asoc_machine_probe()`. `struct tegra_asoc_data` selects the card template, MCLK formula, codec name, jack options, common widgets/controls/ops, and AC97 behavior. `struct tegra_machine` stores resolved clocks, GPIO descriptors, cached clock rates, and shared jack objects. Static `snd_soc_dai_link` and `snd_soc_card` instances describe WM8753, WM9712, MAX98090, MAX98088/98089, SGTL5000, TLV320AIC23, RT5677, RT5640, ALC5632, RT5631, and CPCAP cards.

## Control flow
Probe obtains match data, binds the chosen card to the platform device, gets optional GPIOs, parses card name and routing, resolves codec/I2S or AC97 phandles, optionally installs common DAPM controls/widgets and `hw_params`, gets clocks, applies legacy clock-parent fixes, sets fixed AC97 clocks when needed, enables MCLK, and registers the card. Runtime DAI initialization creates headphone/headset/mic jacks based on GPIOs and flags. `tegra_machine_hw_params()` chooses a PLLA base clock from sample-rate family, updates PLLA/PLLA_OUT0/MCLK when needed, and calls `snd_soc_dai_set_sysclk()` on the codec.

## Dependencies
The code depends on ASoC core, OF, clock framework, GPIO descriptors, jack GPIO helpers, and codec drivers named by each DAI link. It expects DT properties such as `nvidia,model`, `nvidia,audio-routing`, `nvidia,audio-codec`, `nvidia,i2s-controller`, or `nvidia,ac97-controller`.

## Integration points
Codec-specific machine files such as `tegra_wm8903.c` and `tegra_wm8962.c` reuse the exported probe/init helpers. CPU DAI and platform phandles normally point to Tegra I2S controllers. DAPM events drive speaker, mic, and headphone mute GPIOs.

## Risks
The card templates are static global objects, so they assume one active instance per compatible. Missing or stale DT clock-parent properties trigger legacy reparenting. Common jack objects are also static. Incorrect MCLK formulas or unsupported sample rates fail `hw_params()` or produce codec clocking issues.

## Test/build signals
Build signals are exported symbol resolution and the `tegra-audio` platform driver. Runtime signals include phandle parse errors, GPIO/clock probe deferrals, warnings for legacy clock setup, and `devm_snd_soc_register_card()` failures. Functional tests should exercise each compatible, jack detection, DAPM GPIO transitions, AC97 fixed-rate setup, and 44.1/48 kHz clock-family switches.
