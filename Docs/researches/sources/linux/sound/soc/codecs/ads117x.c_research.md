# Research: sources/linux/sound/soc/codecs/ads117x.c

## Purpose
Implements a minimal platform ASoC codec driver for TI ADS1174/ADS1178 ADCs with fixed capture capabilities and no register-control path.

## Important APIs/Data Structures
Defines DAPM input widgets `Input1` through `Input8`, routes each input to `Capture`, and a capture-only DAI named `ads117x-hifi` with 1-32 channels, 8-48 kHz rates, and 16-bit little-endian samples.

## Control Flow
Platform probe registers the component and DAI through `devm_snd_soc_register_component()`. There are no DAI ops, controls, regmap, bias callbacks, or runtime state.

## Dependencies
Depends on platform driver infrastructure, ASoC, and optional OF matching.

## Integration Points
Matches `ti,ads1174` and `ti,ads1178` device-tree compatibles. Machine drivers must provide clocking/format behavior on the CPU side because this codec driver is declarative.

## Risks
The DAI allows up to 32 capture channels despite only eight DAPM input widgets, likely reflecting TDM possibilities but worth checking with machine configuration. No format-setting hook means board code must match hardware externally.

## Test/Build Signals
Build should produce a platform driver and OF table when enabled. Runtime success is simple component registration and PCM capture startup with the advertised fixed format/rate set.
