# Research: sources/linux/sound/soc/atmel/mikroe-proto.c

## Purpose
This file implements a simple device-tree ASoC machine driver for the MikroElektronika PROTO audio board with a WM8731 codec. It connects one CPU I2S controller, one WM8731 codec DAI, and the CPU platform component into a single sound card.

## Important APIs and Data Structures
- `snd_proto` is the static `struct snd_soc_card` with DAPM widgets/routes for headphone and microphone jacks.
- `snd_proto_probe()` allocates the DAI link and component arrays, parses device-tree phandles, derives the DAI format, and registers the card.
- `snd_proto_init()` sets the WM8731 codec sysclk to the fixed 12.288 MHz board crystal using `snd_soc_dai_set_sysclk()`.
- DAPM widgets and routes describe headphone outputs, MICIN, Mic Bias, and Microphone Jack wiring.

## Control Flow
Probe requires a device node, parses `model`, allocates one DAI link and three link components, binds codec from `audio-codec`, binds CPU and platform from `i2s-controller`, parses format and clock-master information, rejects split bit/frame masters, sets `dai_fmt`, and calls `devm_snd_soc_register_card()`. During card bring-up, the DAI link init callback programs the WM8731 SYSCLK.

## Dependencies
The file depends on ASoC machine-driver APIs, device-tree parsing helpers, platform devices, and the WM8731 codec header. It relies on a separate CPU DAI driver for the referenced I2S controller and a codec driver exposing `wm8731-hifi`.

## Integration Points
The compatible string is `mikroe,mikroe-proto`. Required properties are `model`, `audio-codec`, and `i2s-controller`; optional standard simple-card-style clock-provider properties influence `dai_fmt`. The driver integrates with ALSA DAPM through board-level microphone and headphone routes.

## Risks
The sound card is static global state, so multiple instances would not be independent. The code must put parsed phandles on all error paths; current flow handles codec, CPU, and master phandles explicitly. Clock-master parsing requires bitclock and frame masters to be the same node, limiting more complex topologies.

## Test and Build Signals
Build signals include successful compilation with WM8731 codec support and ASoC OF helpers. Runtime signals are successful card registration, WM8731 sysclk setup at 12.288 MHz, correct DAPM jack routes, and probe failures when required phandles are absent.
