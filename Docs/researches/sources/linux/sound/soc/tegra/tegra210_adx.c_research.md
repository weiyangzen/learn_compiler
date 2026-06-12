# Research: sources/linux/sound/soc/tegra/tegra210_adx.c

## Purpose
This file implements the Tegra ADX ASoC demultiplexer. ADX accepts one input stream and splits/remaps its bytes into four output streams through a hardware map RAM and byte-enable masks, with Tegra210 and Tegra264 variants.

## Important APIs/Data Structures
- `struct tegra210_adx`: driver state containing regmap, map RAM shadow, byte-mask shadow, and SoC metadata.
- `struct tegra210_adx_soc_data`: SoC-specific regmap, max channel count, map RAM depth, byte-mask count, optional extra controls, and Tegra264 CYA offset.
- `tegra210_adx_write_map_ram`: writes sequential map RAM data and input byte enable registers from cached ALSA control state.
- `tegra210_adx_startup`: waits for disabled status, asserts soft reset, and waits for reset completion before input startup.
- `tegra210_adx_set_audio_cif`: validates channel count and PCM format, then programs RX or TX CIF controls.
- `tegra210_adx_get_byte_map` and `tegra210_adx_put_byte_map`: expose byte mapping controls where value `256` means disabled.
- Regmap access policies: separate Tegra210 and Tegra264 readable/writeable/volatile register callbacks.

## Control Flow
Probe selects SoC data, maps registers, creates a regmap, enables cache-only mode, allocates `map` and `byte_mask` shadows sized by SoC RAM depth, adjusts the input DAI channel maximum, registers the component and DAIs, and enables runtime PM.

The RX/input DAI startup ensures the ADX block is inactive and resets it before a new session. `hw_params` for the input DAI programs `TEGRA210_ADX_RX_CIF_CTRL`; `hw_params` for output DAIs programs `TEGRA210_ADX_TX1_CIF_CTRL` plus a per-output stride. Runtime resume syncs the regcache and then rewrites map RAM and byte masks because the hardware RAM is programmed through a sequential access port.

ALSA "Byte Map N" controls update the cached byte map and mask. A control value in 0..255 enables the byte slot and stores that byte index. Any other allowed value, practically 256 due to the control max, clears the enable bit and stores zero.

## Dependencies
- ALSA SoC DAI, component, DAPM, and control infrastructure.
- Linux regmap with flat cache and register defaults.
- Tegra CIF helpers `tegra_set_cif` and `tegra264_set_cif`.
- Runtime PM and platform device/OF matching.
- Hardware map RAM semantics defined by `tegra210_adx.h`.

## Integration Points
- Registers as platform driver `tegra210-adx` for `nvidia,tegra210-adx` and `nvidia,tegra264-adx`.
- Exposes DAIs `ADX-RX-CIF` and `ADX-TX1-CIF` through `ADX-TX4-CIF` for AHUB graph routing.
- DAPM routes connect XBAR input to RX, then to TX1..TX4, and back to each TX output's XBAR endpoint.
- Tegra264 adds another bank of byte-map controls and uses wider 32-channel CIF programming.

## Risks
- Byte map and enable state are shadowed in memory; losing runtime resume ordering would leave hardware map RAM stale even though controls report configured values.
- The getter relies on byte mask state to represent control value 256 because the byte map is stored as `unsigned char`; this convention must stay consistent with the put path.
- DAI channel maxima are modified in a shared static DAI array at probe time, which can be risky if different SoC instances with different max widths coexist.
- `of_match_device` result is not explicitly NULL-checked before dereferencing `match->data`.
- Startup reset only runs on the input DAI, so route sequencing expects the input side to be part of stream activation.

## Test/Build Signals
- Build signals include successful expansion of all 64 base byte-map controls plus Tegra264 extension controls.
- Probe should succeed with regmap initialization and component registration for both supported compatibles.
- Runtime tests should change byte-map controls, suspend/resume, and verify demultiplexed output routing remains intact.
- Failure signals include `failed to stop ADX`, `failed to reset ADX`, unsupported format or invalid channel errors, and component-control registration errors.
