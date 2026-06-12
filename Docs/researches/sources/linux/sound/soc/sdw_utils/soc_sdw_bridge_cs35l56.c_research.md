# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_bridge_cs35l56.c

## Purpose
This file provides SoundWire machine-driver helper functions for a CS42L43-to-CS35L56 sidecar speaker bridge. It adds a codec-to-codec ASP DAI link and configures two CS35L56 smart amplifiers.

## Important APIs/Data Structures
Important objects are `bridge_widgets`, `bridge_map`, `bridge_cs35l56_name_prefixes`, `asoc_sdw_bridge_params`, and `bridge_dai_template`. Exported APIs are `asoc_sdw_bridge_cs35l56_count_sidecar()`, `asoc_sdw_bridge_cs35l56_add_sidecar()`, and `asoc_sdw_bridge_cs35l56_spk_init()`.

## Control Flow
Counting increments DAI and codec-conf counts when `SOC_SDW_SIDECAR_AMPS` is set. Add-sidecar copies the bridge DAI template and emits codec prefixes `AMPL` and `AMPR`. ASP init adds a "Bridge Speaker" widget and routes, applies CS35L56 volume limits, configures codec TDM slots and sysclk at 3.072 MHz, and configures CPU DAI TDM slots. Speaker init increments amplifier count when sidecar amps are present.

## Dependencies
It depends on ASoC DAPM/DAI APIs, `sound/soc_sdw_utils.h`, CS35L56 volume-limit helper `asoc_sdw_cs35l56_volume_limit()`, and machine-driver private quirk state.

## Integration Points
`soc_sdw_cs42l43.c` delegates speaker init to `asoc_sdw_bridge_cs35l56_spk_init()`. Generic SoundWire machine drivers can call count/add helpers while constructing card links and codec configurations.

## Risks
The bridge DAI template uses fixed component names (`cs42l43-codec`, `spi-cs35l56-left`, `spi-cs35l56-right`). The helper assumes exactly two sidecar amps and fixed 4-slot, 16-bit, 48 kHz-derived BCLK configuration.

## Test/Build Signals
Runtime signals include added sidecar DAI link, `AMPL`/`AMPR` codec prefixes, Bridge Speaker DAPM routes, volume limit success, and TDM/sysclk programming on both codec and CPU DAIs.
