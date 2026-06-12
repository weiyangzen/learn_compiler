# Research: sources/linux/sound/soc/sophgo/cv1800b-sound-adc.c

## Purpose
This file implements an ASoC codec driver for the internal CV1800B/SG2002 RXADC capture block.

## Important APIs/Data Structures
`struct cv1800b_priv` stores MMIO registers, device, and current MCLK rate. Register masks define ADC/I2S enable, CIC decimation, gain fields, mute bits, and clock dividers. The DAI is `adc-hifi`; the component exposes `Internal I2S Capture Volume` through custom get/set callbacks and TLV scale.

## Control Flow
Probe maps registers and registers the codec component plus DAI. Machine drivers set MCLK via `.set_sysclk`. `hw_params` computes and programs BCLK divider from MCLK, sample rate, 16-bit stereo width, and a fixed delay value, then initializes ADC decimation. Trigger enables or disables RXADC and I2S TX bits. Volume get decodes hardware gain fields; volume set writes predefined gain encodings for left and right channels.

## Dependencies
It depends on platform device/OF matching, MMIO helpers, ASoC component/DAI APIs, TLV controls, and bitfield helpers.

## Integration Points
The OF compatible is `sophgo,cv1800b-sound-adc`. It is expected to be wired to a CV1800B I2S/TDM controller through a machine driver or simple-audio-card.

## Risks
Only 48 kHz, S16_LE capture is advertised. Divider setup fails if MCLK is missing or incompatible. Volume mapping relies on a vendor gain table and clamps to 24 steps.

## Test/Build Signals
Build with `CONFIG_SND_SOC_CV1800B_ADC_CODEC`. Runtime tests should verify DT probe, `set_sysclk`, 48 kHz capture, trigger enable/disable, and mixer volume round-trip.
