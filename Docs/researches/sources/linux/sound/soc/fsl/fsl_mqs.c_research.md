# Research: sources/linux/sound/soc/fsl/fsl_mqs.c

## Purpose

`fsl_mqs.c` implements the Freescale/NXP MQS ASoC codec driver. MQS is a simple medium-quality stereo output block; the driver validates DAI format, programs clock divider and oversampling fields, toggles enable state around playback, supports several register backends, and handles runtime PM.

## Important APIs/Data Structures

- `enum reg_type` identifies whether the MQS control register lives in the module's own MMIO space, a syscon/GPR regmap, or a System Manager/SCMI-controlled register.
- `struct fsl_mqs_soc_data` describes backend type, System Manager index, register offset, and bit masks/shifts for enable, reset, oversample, and divider fields.
- `struct fsl_mqs` stores the regmap, `mclk`, optional `ipg` clock, SoC data, and cached control register value.
- `fsl_mqs_hw_params()` derives the divider from `mclk` and sample rate.
- `fsl_mqs_set_dai_fmt()` accepts only left-justified, normal bit/frame clock, codec bit/frame clock consumer mode.
- Startup/shutdown set and clear the MQS enable bit.
- Regmap configs cover MMIO and System Manager backends.

## Control Flow

Probe allocates private state and resolves SoC data. For GPR-backed variants it obtains a `gpr` phandle and syscon regmap; for System Manager variants it creates a regmap using custom SCMI read/write callbacks; for own-register variants it maps MMIO and initializes an MMIO regmap with the `core` clock. It then gets `mclk`, enables runtime PM, and registers a stereo playback-only DAI/component.

During stream setup, `set_fmt` rejects unsupported formats or provider modes. Startup enables MQS. `hw_params` computes `div = mclk / (32 * lrclk * 2 * 8)`, requires an exact divisor in the 1..256 range, writes `div - 1`, and selects 32x oversampling. Shutdown disables MQS. Runtime suspend reads and caches the control register, disables clocks, and runtime resume reenables clocks and restores the cached register.

## Dependencies

The driver depends on ALSA SoC/PCM APIs, Linux clocks, regmap, syscon, i.MX GPR definitions, runtime PM, OF matching, and optional SCMI misc control helpers gated by `CONFIG_IMX_SCMI_MISC_DRV`.

## Integration Points

- Device tree compatibles include i.MX8QM, i.MX6SX, i.MX93, i.MX95 AON/NETC, and i.MX943 AON/wakeup variants.
- GPR variants require a `gpr` phandle; own-register variants require a memory resource and `core` clock; all variants require `mclk`.
- The DAI is named `fsl-mqs-dai`, supports stereo playback only, 44.1/48 kHz, and S16_LE.
- System Manager variants use SCMI control indices from firmware headers.

## Risks

Clock divider calculation logs an error but returns success even when it cannot program an exact divider, so bad clock trees may fail silently to higher layers. Runtime PM calls clock helpers even when `ipg` is only set for own-register variants; backend differences must be checked carefully. System Manager read/write depends on `CONFIG_IMX_SCMI_MISC_DRV` and exact control offsets. This snapshot shows a duplicated `if (IS_ERR(mqs_priv->regmap))` line in the System Manager path, a build/review signal for the source copy.

## Test/Build Signals

Build signals include successful compilation with selected GPR/syscon and optional SCMI support. Runtime signals include successful probe on each compatible backend, accepted left-justified slave DAI format, exact divider programming for 44.1/48 kHz clock plans, MQS enable toggling on stream startup/shutdown, and control register restoration across runtime suspend/resume.
