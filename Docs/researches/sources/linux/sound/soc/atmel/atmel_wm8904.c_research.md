# Research: sources/linux/sound/soc/atmel/atmel_wm8904.c

## Purpose
This is the Atmel board machine driver for systems using an SSC controller with a WM8904 codec. It parses device tree card data, claims the SSC audio DAI, configures the WM8904 clocking during hw_params, and registers a one-link ASoC card.

## Important APIs and Data Structures
Key objects are `atmel_asoc_wm8904_dapm_widgets`, `atmel_asoc_wm8904_dailink`, `atmel_asoc_wm8904_card`, and `atmel_asoc_wm8904_ops`. Important functions are `atmel_asoc_wm8904_hw_params()`, `atmel_asoc_wm8904_dt_init()`, `probe()`, and `remove()`.

## Control Flow
Probe sets `card->dev`, parses `atmel,model` and `atmel,audio-routing`, reads `atmel,ssc-controller` and `atmel,audio-codec` phandles, stores CPU/platform/codec OF nodes in the DAI link, gets the SSC alias ID, calls `atmel_ssc_set_audio(id)`, and registers the card. During hw_params it programs the WM8904 FLL from a 32.768 kHz MCLK to `rate * 256`, then selects FLL as codec sysclk. Remove unregisters the card and releases the SSC.

## Dependencies
It depends on OF, ASoC machine-card APIs, WM8904 codec DAI definitions, and the Atmel SSC allocation API from `atmel_ssc_dai.h`.

## Integration Points
It binds `atmel,asoc-wm8904`, connects the SSC CPU/platform DAI to codec DAI `wm8904-hifi`, and exposes DAPM endpoints for headphone, mic, and line input.

## Risks
The DAI format sets codec bit/frame provider mode, so board wiring and SSC configuration must match. Probe depends on a valid `ssc` OF alias; missing aliases or phandles fail the card. The global static card/link objects mean one instance is expected.

## Test and Build Signals
Build signals include successful linkage to WM8904 and SSC helper symbols. Runtime signals are card registration, SSC claim/release balance, WM8904 PLL/sysclk programming for each stream rate, and DAPM routes parsed from device tree.
