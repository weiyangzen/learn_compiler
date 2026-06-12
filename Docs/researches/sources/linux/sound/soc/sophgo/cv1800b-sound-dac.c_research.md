# Research: sources/linux/sound/soc/sophgo/cv1800b-sound-dac.c

## Purpose
This file implements an ASoC codec driver for the internal CV1800B/SG2002 TXDAC playback block.

## Important APIs/Data Structures
`struct cv1800b_priv` stores MMIO registers and device. Register masks control TXDAC enable, I2S RX enable, CIC decimation, initialization delay, and overwrite mute bits. The exported ASoC DAI is `dac-hifi`.

## Control Flow
Probe maps the register resource and registers the component/DAI. `hw_params` accepts only 48 kHz, clears overwrite mute so playback consumes I2S data, sets decimation to 64, and programs vendor-tested initialization delay `0x19`. Trigger commands enable or disable TXDAC and I2S RX bits. The internal mute helper controls overwrite-enable bits for both channels.

## Dependencies
It depends on platform/OF matching, MMIO access, ASoC codec/DAI APIs, and bitfield helpers.

## Integration Points
The OF compatible is `sophgo,cv1800b-sound-dac`. It pairs with the Sophgo TDM/I2S controller and machine-card wiring for playback.

## Risks
The driver supports only stereo 48 kHz S16_LE. There is no exposed ALSA mixer mute despite internal overwrite support. Delay and decimation values are vendor-specific constants.

## Test/Build Signals
Build with `CONFIG_SND_SOC_CV1800B_DAC_CODEC`. Runtime validation should check DT probe, 48 kHz playback setup, reject non-48 kHz rates, and trigger register toggling.
