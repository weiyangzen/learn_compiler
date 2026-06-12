# Research: sources/linux/sound/soc/codecs/tlv320adcx140.c

## Purpose
This file implements the ALSA SoC I2C driver for TI TLV320ADC3140/5140/6140 ADC family devices. It provides capture DAI support up to eight channels, regmap paging, DAPM input/output routing, digital/analog gain controls, DRE/AGC controls, power sequencing, reset handling, and DT-configured GPI/GPO/PDM/MICBIAS behavior.

## Important APIs/Data Structures
- `struct adcx140_priv` stores regulators, optional reset GPIO, regmap, device, MICBIAS and phase-calibration flags, DAI format, and slot width.
- `adcx140_i2c_regmap` uses 8-bit registers/values, flat cache, 128-byte page ranges, a write access table, and volatile reset/status registers.
- `adcx140_snd_controls` exposes analog mic gain, DRE/AGC thresholds and gains, per-channel digital output volumes, phase calibration, biquad count, and channel summation.
- DAPM widgets model MIC inputs, analog/digital muxes, MIC gain blocks, channel ADCs, digital channels, ASI output switches, DRE enable paths, resistor selections, PDM clock divider, and decimation filter.
- `adcx140_dai_ops` handles hardware parameters, DAI format, and TDM slot validation.
- Power helpers `adcx140_pwr_ctrl()`, `adcx140_pwr_on()`, `adcx140_pwr_off()`, and `adcx140_set_bias_level()` coordinate register power bits, regulators, reset, and regcache.

## Control Flow
I2C probe allocates state, requests `avdd`/`iovdd`, optional reset GPIO, optional `areg`, initializes regmap, puts regcache in cache-only mode, and registers the component. Component probe resets the device, wakes it, configures internal/external analog regulator selection, parses MICBIAS, PDM edge, GPI, GPIO, GPO, and ASI TX drive properties, writes BIAS configuration, then powers the ADC/PLL/bias domains. DAI format changes power down the core, update ASI format/master/polarity/offset bits, and power back up. Hardware params similarly power down, update word length, and restore power.

## Dependencies
The driver depends on `tlv320adcx140.h` for register and bit definitions, Linux I2C, regulator, optional reset GPIO, firmware-node property APIs, regmap, and ASoC control/DAPM/DAI APIs.

## Integration Points
Device-tree compatibles are `ti,tlv320adc3140`, `ti,tlv320adc5140`, and `ti,tlv320adc6140`; I2C IDs mirror those names. Machine drivers use DAI `tlv320adcx140-codec`, stream `Capture`, and 2 to 8 capture channels. Board DT can configure `ti,mic-bias-source`, `ti,vref-source`, `ti,pdm-edge-select`, `ti,gpi-config`, `ti,gpio-config`, `ti,gpo-config-*`, and `ti,asi-tx-drive`.

## Risks
- `set_tdm_slot()` only validates adjacent lower TX masks and stores `slot_width`; it does not program arbitrary slot maps.
- Power is toggled around some format/width register writes; sequencing regressions can leave regcache or hardware power state inconsistent.
- Several DT array parsers accept counts up to a maximum but then index fixed elements, so malformed short arrays are risky.
- Phase calibration is stored as a software boolean and only written during power-up control.
- The regmap write table must include any future registers before controls can write them.

## Test/Build Signals
Build with I2C, regulator, GPIO, OF/ACPI property, regmap, and ASoC. Runtime validation should cover bias transitions from OFF/STANDBY/PREPARE, reset GPIO and software reset paths, supported rates and widths, I2S/left-justified/DSP formats, PDM routing, 2/4/8 channel capture, DT GPI/GPO programming, and regcache sync after power cycling.
