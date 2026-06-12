# Research: sources/linux/sound/soc/codecs/tlv320aic32x4.c

## Purpose
`tlv320aic32x4.c` is the shared ASoC component driver for TLV320AIC32x4/TLV320AIC32x6 codecs and the TAS2505 playback amplifier variant. It owns audio controls, DAPM topology, DAI configuration, regulator/reset handling, sample-rate clock programming, and model-specific component registration.

## Important APIs/Data Structures
- `struct aic32x4_priv` stores regmap, power configuration, GPIO reset, supplies, setup data, codec type, MCLK name, and current DAI format.
- Exported `aic32x4_probe()` and `aic32x4_remove()` are called by I2C/SPI wrappers.
- `aic32x4_regmap_config` defines the paged 128-register window and max register.
- `aic32x4_ops` implements `hw_params`, `mute_stream`, `set_fmt`, and `set_sysclk`.
- `soc_component_dev_aic32x4` and `soc_component_dev_aic32x4_tas2505` describe model-specific controls and DAPM routes.

## Control Flow
Probe allocates private data, parses OF properties, obtains and enables regulators, deasserts reset, writes the software reset register, registers internal clocks, and registers either the full codec component/DAI or TAS2505 component/DAI. Component probe obtains internal clocks, sets codec clock parent to PLL and BCLK divider parent to MDAC, applies platform power flags and mic PGA routing, toggles ADCs as a workaround, and waits for reference power-up. `set_fmt()` programs master/consumer mode and serial data format. `hw_params()` searches ADC/DAC divider combinations, programs PLL/divider clocks, writes AOSR/DOSR, sets word length, and maps DAC channels. Bias transitions enable or disable selected internal clocks.

## Dependencies
- ASoC component, DAI, DAPM, kcontrol, TLV, and PCM parameter APIs.
- Regulator framework for `iov`, optional `ldoin`, `dv`, and `av`.
- GPIO descriptor API for optional active-low reset.
- Common clock framework via `aic32x4_register_clocks()` and named internal clocks.
- Platform data definitions from `<sound/tlv320aic32x4.h>` and local registers from `tlv320aic32x4.h`.

## Integration Points
- Bus wrappers provide regmap setup and model type.
- Machine drivers interact through DAI `tlv320aic32x4-hifi` or `tas2505-hifi`, set sysclk/fmt, and create DAPM routes to pins.
- Device tree supplies `clock-names`, optional reset GPIO, and optional `aic32x4-gpio-func`.
- The clock helper file exposes the internal PLL/divider names used during component probe and hw_params.

## Risks
- `aic32x4_setup_gpios()` contains an extra closing brace in the shown source, which would be a syntax/build failure if not hidden by local patch context.
- `aic32x4_hw_params()` ignores the return value from `aic32x4_setup_clocks()`, so later word-length/channel programming can succeed after clock setup failed.
- `devm_clk_bulk_get()` is called repeatedly in hot paths/bias paths, which is unusual and can complicate lifetime or error behavior.
- Regulator topology is strict: missing `iov` or missing both `ldoin` and `dv`/`av` prevents probe.
- Clock-search behavior depends on exact rounded rates from the internal clock provider and can reject board clock combinations.

## Test/Build Signals
- Build requires the shared codec object plus at least one bus wrapper and the clock helper.
- Probe should show supplies enabled, reset released, and an ASoC component/DAI registered.
- Functional tests should cover 8 kHz through 192 kHz for AIC32x4 and up to 96 kHz for TAS2505, supported sample widths, mono/stereo playback, capture paths, mute controls, and suspend/remove regulator cleanup.
