# Research: sources/linux/sound/soc/ti/davinci-evm.c

## Purpose
This file implements a DaVinci EVM ASoC machine driver for boards using a TLV320AIC3X codec connected to a McASP controller. It handles card registration, codec/CPU phandles, codec clock programming, optional master clock enabling, and board DAPM routing.

## Important APIs/data structures
`struct snd_soc_card_drvdata_davinci` stores optional `mclk` and codec `sysclk`. `evm_ops` provides startup, shutdown, and `hw_params()` callbacks. `evm_aic3x_init()` installs board widgets and routes or parses DT routing. `evm_dai_tlv320aic3x` defines the DAI link with DSP_B format, CPU bit/frame provider mode, and inverted bit clock.

## Control flow
Probe selects the DAI link from OF match data, parses `ti,audio-codec` and `ti,mcasp-controller`, assigns CPU/platform/codec OF nodes, parses `ti,model`, gets optional `mclk`, allocates driver data, reads `ti,codec-clock-rate` or derives it from MCLK, optionally sets MCLK rate, stores drvdata, and registers the card. At stream startup MCLK is enabled; shutdown disables it. `hw_params()` sets the codec sysclk and tries to set the CPU DAI sysclk, ignoring `-ENOTSUPP`. Init creates DAPM widgets and either parses `ti,audio-routing` or installs built-in routes.

## Dependencies
The driver depends on OF platform matching, clock framework, ASoC card/DAI APIs, TLV320AIC3X codec support via Kconfig, and a McASP controller phandle.

## Integration points
Kconfig symbol `SND_SOC_DAVINCI_EVM` builds this machine driver and selects the codec. The CPU DAI is provided by `davinci-mcasp.c`; the platform component is the same McASP OF node.

## Risks
The card and DAI link are static globals mutated at probe, so concurrent instances are unsafe. Phandle references are manually released only on error paths. If neither `ti,codec-clock-rate` nor MCLK is available, probe fails. Requested MCLK rates may be rounded by the clock provider.

## Test/build signals
Build requires DaVinci, I2C, TLV320AIC3X, and McASP support. Runtime signals include phandle parse failures, missing clock/rate errors, MCLK rounding warnings, and card registration failures. Tests should validate DT routing, startup/shutdown clock gating, sysclk programming, and stream operation at the configured codec rate.
