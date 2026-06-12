# Research: sources/linux/sound/soc/tegra/tegra210_dmic.c

## Purpose
This file implements the Tegra210 DMIC ASoC driver. It exposes digital microphone capture DAIs, configures DMIC clocking and filters, programs the AHUB CIF output, and provides controls for boost gain, channel selection, OSR, LR polarity, and mono/stereo conversion.

## Important APIs/Data Structures
- `struct tegra210_dmic`: runtime state with DMIC clock, regmap, conversion settings, boost gain, channel selection, OSR, and LR polarity.
- `tegra210_dmic_hw_params`: derives client channel count from channel-select mode, sets DMIC clock rate from OSR and sample rate, programs DMIC control bits, gain, and CIF format.
- Control callbacks for boost gain, channel select, mono-to-stereo, stereo-to-mono, OSR value, and LR polarity.
- DAI table with `DMIC-CIF` and `DMIC-DAP` capture DAIs.
- DAPM widgets/routes connecting MIC to DAP capture, TX, CIF capture, and XBAR capture.
- Regmap readable/writeable/volatile callbacks and register defaults for filter and CIF setup.

## Control Flow
Probe initializes defaults (`OSR_64`, stereo channel select, left polarity, no boost, stereo-to-mono CH0), obtains the `dmic` clock, maps registers, initializes regmap in cache-only mode, registers the ASoC component and DAIs, and enables runtime PM.

On `hw_params`, the driver computes CIF channel counts based on the selected DMIC input mode, calculates clock rate as `64 << osr_val` times sample rate, sets the DMIC clock, writes LR polarity/OSR/channel-select bits, calculates Q23 boost gain through the LP filter gain register, maps PCM format to CIF audio bits, fixes client bits to 24, applies conversion controls, and programs `TEGRA210_DMIC_TX_CIF_CTRL`.

Runtime resume enables the DMIC clock and syncs the regcache. Runtime suspend marks the cache dirty, switches to cache-only mode, and disables the clock.

## Dependencies
- ALSA SoC component, DAI, DAPM, and mixer-control APIs.
- Linux common clock framework and runtime PM.
- Linux regmap flat cache and register defaults.
- `div_u64` for boost gain scaling.
- Tegra CIF helper `tegra_set_cif`.

## Integration Points
- Registers platform driver `tegra210-dmic` for `nvidia,tegra210-dmic`.
- Connects to AHUB through route names `XBAR-RX`, `XBAR-Capture`, and `CIF-Capture`.
- Uses the hardware LP biquad gain register as a software-visible "Boost Gain Volume" control while defaulting LP filters to pass-through coefficients.
- CIF client/audio configuration adapts DMIC channel selection to AHUB stream format.

## Risks
- Clock rate depends directly on sample rate and OSR; unsupported clock rates fail `hw_params`.
- Boost gain multiplies a Q23 default by a user control with 100x scaling, so very high values rely on the configured max and 64-bit intermediate.
- CIF client bits are always 24 even for S16 or S32 audio formats; this is intentional for DMIC output but easy to misread.
- Channel select controls change `client_ch`, so user-space control state must match the expected capture stream channel count.
- No explicit soft-reset sequence is present in stream startup, so hardware state recovery relies on regcache/defaults and enable sequencing.

## Test/Build Signals
- Build confirms all controls, DAPM routes, regmap defaults, and OF match registration.
- Probe should succeed with a valid `dmic` clock and MMIO resource.
- Runtime tests should cover S16/S24/S32 capture, OSR 64/128/256 clock rates, mono left/right and stereo modes, boost gain changes, and suspend/resume.
- Failure signals include `can't set DMIC clock rate`, `unsupported format!`, invalid client-channel errors, clock enable errors, and component registration failures.
