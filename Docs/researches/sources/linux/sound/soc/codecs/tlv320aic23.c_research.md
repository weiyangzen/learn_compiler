# Research: sources/linux/sound/soc/codecs/tlv320aic23.c

## Purpose
This file is the shared ALSA SoC codec implementation for the TI TLV320AIC23 stereo codec. It defines the regmap config, mixer controls, DAPM topology, sample-rate selection, DAI operations, bias handling, resume cache sync, and the common probe used by I2C and SPI wrappers.

## Important APIs/Data Structures
- `tlv320aic23_regmap` is exported for transport wrappers and uses 7-bit register addresses, 9-bit values, reset as max register, and RBTREE cache.
- `struct aic23` stores the regmap, MCLK, and currently requested ADC/DAC rates so full-duplex streams can share one sample-rate register.
- Rate helper tables (`bosr_usb_divisor_table`, `sr_valid_mask`, `sr_adc_mult_table`, `sr_dac_mult_table`) and `find_rate()` choose sample-rate register settings.
- `tlv320aic23_snd_controls` exposes digital playback volume/switch, line input switch/volume, mic controls, sidetone, and de-emphasis.
- DAPM widgets/routes model DAC, ADC, capture source mux, output mixer, line/mic inputs, and headphone/line outputs.
- `tlv320aic23_probe()` is exported and registers the component plus `tlv320aic23-hifi` DAI.

## Control Flow
Transport probe creates regmap and calls `tlv320aic23_probe()`. Component probe resets the codec, sets default de-emphasis, unmutes inputs, disables bypass/mic mute bits, sets default output volume, and activates the codec. `hw_params()` tracks requested playback/capture rates, computes a shared sample-rate register value, and programs word length. `prepare()` sets active, `shutdown()` deactivates when no streams remain and clears per-direction requested rates, and `mute_stream()` toggles DAC mute. Bias level transitions control power and active registers.

## Dependencies
The core depends on Linux regmap, ASoC DAI/control/DAPM/TLV APIs, PCM params, and `tlv320aic23.h` for register definitions and exported declarations. I2C and SPI wrappers provide the transport-specific regmap.

## Integration Points
`tlv320aic23-i2c.c` and `tlv320aic23-spi.c` both use the exported regmap config and probe. Machine drivers connect to DAI `tlv320aic23-hifi`, streams `Playback` and `Capture`, and route pins `LHPOUT`, `RHPOUT`, `LOUT`, `ROUT`, `LLINEIN`, `RLINEIN`, and `MICIN`.

## Risks
- `find_rate()` returns a packed register value even if no valid match is found; callers check `< 0`, but the current function does not return negative on failure.
- A single sample-rate register must satisfy both ADC and DAC, so full-duplex mismatched rates depend on approximate matching.
- `hw_params()` does not reject unsupported widths in the switch default; unsupported widths would leave word length unchanged.
- Bias and shutdown sequencing is simple and relies on component active state.

## Test/Build Signals
Build both core and at least one transport wrapper. Runtime tests should cover I2C/SPI probe, playback and capture at common rates, full-duplex rate negotiation, 16/20/24/32-bit formats, DAC mute, line/mic capture source routing, DAPM output paths, suspend/resume cache sync, and bias OFF/STANDBY/ON transitions.
