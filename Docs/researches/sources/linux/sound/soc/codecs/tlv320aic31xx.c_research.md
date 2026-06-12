# Research: sources/linux/sound/soc/codecs/tlv320aic31xx.c

## Purpose
This file implements an ALSA SoC I2C driver for the TI TLV320AIC31xx and TLV320DAC31xx codec family. It supports variant-specific controls and DAPM graphs, PLL/clock setup, playback/capture DAIs, regulators, reset, jack detection interrupts, output common-mode voltage configuration, and optional DAC3100 filter-coefficient firmware loading.

## Important APIs/Data Structures
- `struct aic31xx_priv` stores component, regmap, codec type, reset GPIO, MICBIAS setting, regulator supplies/notifiers, jack pointer, sysclk/P-divider, selected rate-div table line, master-route state, IRQ, and output common-mode voltage.
- `aic31xx_i2c_regmap` uses 8-bit registers/values, 128-byte page ranges, RBTREE cache, volatile status/reset/headset registers, and read-only interrupt/status flags.
- `struct aic31xx_rate_divs` and `aic31xx_divs` map MCLK/P and sample rate to PLL, DAC, ADC, oversampling, and divider values.
- Control arrays are split into common controls, ADC-capable controls, stereo class-D controls, and mono class-D controls.
- DAPM widgets/routes are split into common, DAC-only, AIC ADC, stereo class-D, mono class-D, and dynamic codec-master clock routes.
- `aic31xx_dai_ops` implements `hw_params`, `set_sysclk`, `set_fmt`, and DAC mute.

## Control Flow
I2C probe initializes regmap in cache-only mode, records codec type from match data or platform data, parses MICBIAS and reset GPIO, obtains six regulators, computes output common-mode voltage, configures optional IRQ registers, optionally loads DAC3100 coefficients, then registers either DAC-only or AIC playback/capture DAI. Component probe registers regulator-disable notifiers, marks cache dirty, adds variant-specific controls and widgets, and sets OCMV. Bias transitions power regulators on/off, reset and sync regcache, and enable/disable PLL/divider clocks. `hw_params()` sets word length, derives BCLK-based sysclk if needed, and calls `aic31xx_setup_pll()`. `set_fmt()` programs master/slave, polarity, data format, DSP_A offset, and dynamic master-mode DAPM routes.

## Dependencies
The driver depends on `tlv320aic31xx.h`, Linux I2C, regmap, regulator, GPIO descriptors, OF/ACPI/fwnode property APIs, firmware loading, threaded IRQs, and ASoC DAI/DAPM/control/jack APIs. It also uses `dt-bindings/sound/tlv320aic31xx.h` for MICBIAS values.

## Integration Points
Supported OF compatibles include `ti,tlv320aic310x`, `ti,tlv320aic311x`, `ti,tlv320aic3100`, `ti,tlv320aic3110`, `ti,tlv320aic3120`, `ti,tlv320aic3111`, `ti,tlv320dac3100`, and `ti,tlv320dac3101`. The AIC DAI is `tlv320aic31xx-hifi`; DAC-only variants use `tlv320dac31xx-hifi`. Boards must provide required regulators and may provide reset GPIO, IRQ, `ai31xx-micbias-vg`, `ai31xx-ocmv`, and DAC3100 coefficient firmware.

## Risks
- Clock setup is table-driven and rejects unsupported MCLK/P and rate combinations; boards must call `set_sysclk()` correctly unless BCLK is used as PLL input.
- Regcache is cache-only until power-on; volatile headset detection configuration must be restored separately.
- Dynamic DAPM master routes must remain synchronized with DAI clock provider mode to keep BCLK/WCLK active.
- IRQ handling logs short-circuit/overflow conditions and reports jack state, but depends on volatile status reads and optional jack registration.
- Firmware loading for DAC3100 has a strict 153-byte binary format and writes page 8/9 coefficient memory directly.

## Test/Build Signals
Build with I2C, regulator, GPIO, firmware loader, IRQ, OF/ACPI as applicable, regmap, and ASoC. Runtime tests should cover each codec type's selected controls/routes, regulator power cycling with regcache sync, reset GPIO/software reset, `set_sysclk()` frequency validation, supported sample rates and formats, master/slave DAI modes, DAC mute, jack IRQ reporting, overflow/short-circuit logs, MICBIAS DAPM events, and DAC3100 coefficient firmware success/failure paths.
