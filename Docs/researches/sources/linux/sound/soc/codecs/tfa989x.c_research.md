# Research: sources/linux/sound/soc/codecs/tfa989x.c

## Purpose
This file implements an ALSA SoC I2C driver for NXP/Goodix TFA9890, TFA9895, and TFA9897 smart amplifiers. It provides basic playback by bypassing the undocumented CoolFlux DSP and programming variant-specific initialization sequences.

## Important APIs/Data Structures
- Register and bit definitions are local macros for status, revision, I2S, system control, hidden registers, current sense, and revision IDs.
- `struct tfa989x_rev` binds an expected revision number to an initialization callback.
- `struct tfa989x` stores selected revision data, the `vddd` regulator, and optional receiver-mode GPIO for TFA9897.
- `tfa989x_regmap` uses 8-bit registers and 16-bit values, with status/revision-adjacent volatile/writeable policies.
- DAPM widgets expose `AIFINL`, `AIFINR`, `Amp Input` mux, `AMPE`, `POWER`, and `OUT`.
- The DAI `tfa989x-hifi` supports playback-only S16_LE, mono/stereo, 8 kHz to 48 kHz.

## Control Flow
Probe matches device-tree compatible data to a `tfa989x_rev`, enables `vddd`, initializes regmap, reads and validates the silicon revision, performs an I2C register reset, runs the variant-specific init function, bypasses the DSP, then registers the component/DAI. `tfa989x_hw_params()` maps the requested sample rate into the I2S sample-rate field. For TFA9897, component probe adds an extended `Mode` enum whose put callback also toggles the receiver GPIO.

## Dependencies
The driver depends on I2C, regmap, regulator, optional GPIO descriptor support, and ASoC DAI/DAPM/control APIs. It does not include a separate local header; all definitions are private. It relies on OF match data for selecting variant behavior.

## Integration Points
Device-tree compatibles are `nxp,tfa9890`, `nxp,tfa9895`, and `nxp,tfa9897`. Boards must supply `vddd`; TFA9897 boards may supply an `rcv` GPIO for speaker/receiver mode. Machine drivers connect to DAI `tfa989x-hifi` and route the `OUT` output. Userspace can choose the amplifier input channel through the DAPM enum and, on TFA9897, the `Mode` enum.

## Risks
- The driver intentionally bypasses the DSP, so proprietary speaker protection, volume profiles, and tuning are unavailable.
- Revision validation is strict; mismatched compatible strings fail probe.
- Variant init sequences write undocumented or hidden registers; mistakes can affect amplifier safety or audio quality.
- The sample-rate table only covers up to 48 kHz despite some related devices potentially supporting more.

## Test/Build Signals
Compile with I2C, regulator, GPIO, regmap, and ASoC enabled. Runtime validation should check regulator enable/disable cleanup, revision readback, variant init writes, DSP bypass writes, supported sample-rate programming, and TFA9897 GPIO changes when switching `Mode`.
