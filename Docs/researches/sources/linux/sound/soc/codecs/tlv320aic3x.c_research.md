# Research: sources/linux/sound/soc/codecs/tlv320aic3x.c

## Purpose
`tlv320aic3x.c` is the shared ASoC codec driver for the TLV320AIC3x/AIC33/AIC3007/AIC3104/AIC3106 family. It implements regmap defaults, ALSA controls, DAPM topology, PLL and sample-rate setup, TDM support, power sequencing, regulator events, and model-specific widget additions.

## Important APIs/Data Structures
- `struct aic3x_priv` tracks regmap, supplies, reset GPIO, model, sysclk, DAI mode, TDM delay/slot width, mic-bias voltage, output common-mode voltage, and power state.
- `aic3x_regmap` is the exported shared regmap configuration.
- `aic3x_probe()` and `aic3x_remove()` are exported for bus wrappers.
- `aic3x_dai_ops` implements `hw_params`, `prepare`, `mute_stream`, `set_sysclk`, `set_fmt`, and `set_tdm_slot`.
- Large kcontrol and DAPM arrays define mixers, PGA routes, DAC/ADC paths, mono/class-D outputs, and model-specific additions.

## Control Flow
Probe allocates private state, enables regmap cache-only mode, parses OF GPIO/mic-bias data, obtains reset GPIO and supplies, computes output common-mode voltage, and registers the component/DAI. Bias transitions call `aic3x_set_power()` to enable regulators, release reset, sync regmap cache, apply AIC3007 class-D initialization, and later soft-reset and disable supplies. `hw_params()` chooses word length, fsref, sample-rate dividers, and either PLL bypass or PLL P/R/J/D programming. `prepare()` applies DSP/TDM slot delay. `set_fmt()` programs clock provider/consumer mode and serial format. `aic3x_add_widgets()` adds model-specific DAPM widgets and routes at component init time.

## Dependencies
- ASoC component, DAI, DAPM, TLV, and PCM parameter APIs.
- Regmap with RBTREE cache and volatile register handling.
- Regulator bulk API for `IOVDD`, `DVDD`, `AVDD`, and `DRVDD`.
- GPIO descriptor API for optional exclusive or nonexclusive reset.
- Device-tree properties such as `ai3x-gpio-func`, `ai3x-micbias-vg`, and `ai3x-ocmv`.

## Integration Points
- I2C and SPI wrappers provide regmap transport and model data.
- Machine drivers use the `tlv320aic3x-hifi` DAI and can call sysclk, format, and TDM-slot operations.
- DAPM pin names expose line inputs, DACs, high-power outputs, line outputs, mono outputs, and AIC3007 class-D speaker routes.
- Regulator notifiers mark the regcache dirty and assert reset when supplies are disabled.

## Risks
- PLL setup uses integer search and approximate closest-match logic, so unsupported or odd sysclk rates can fail or produce marginal clocks.
- OF match data in the bus wrappers may not distinguish variants unless ID fallback supplies driver data.
- Power sequencing relies on regcache sync and a 50 ms pop-noise delay; regressions can be audible.
- Shared reset line handling is explicitly uncertain in comments and can disturb sibling devices.
- TDM slot masks must be symmetric, nonzero, and adjacent; unsupported masks fail at runtime.

## Test/Build Signals
- Build requires one bus wrapper and standard ASoC/regmap/regulator/GPIO support.
- Probe should request all four supplies, register controls/widgets, and leave regmap cache-only until bias powers the device.
- Runtime tests should cover PLL bypass and PLL use, 8 kHz to 96 kHz rates, supported sample widths, TDM DSP_A/B delay, mute/unmute, model-specific outputs, and regulator disable/resume behavior.
