# Research: sources/linux/sound/soc/codecs/ab8500-codec.c

## Purpose
This file implements the ASoC codec driver for the ST-Ericsson AB8500 audio macrocell. It exposes the AB8500 audio-bank registers through regmap, publishes two codec DAIs for playback and capture, builds a large DAPM graph for analog, digital, sidetone, ANC, PWM/vibrator, burst FIFO, headset, speaker, line, and microphone paths, and applies board/device-tree microphone and earpiece configuration during component probe.

## Important APIs/data structures
Key state is `struct ab8500_codec_drvdata`, containing the AB8500 audio regmap, a `ctrl_lock` mutex for extended controls, and `sid_status`. The file defines custom regmap callbacks `ab8500_codec_read_reg()` and `ab8500_codec_write_reg()` backed by `abx500_get_register_interruptible()` and `abx500_set_register_interruptible()` against `AB8500_AUDIO`.

The major exported-to-ASoC structures are `ab8500_ctrls`, `ab8500_dapm_widgets`, `ab8500_dapm_routes`, `ab8500_codec_ops`, `ab8500_codec_dai[]`, and `ab8500_component_driver`. The DAI ops are `ab8500_codec_set_dai_fmt()` and `ab8500_codec_set_dai_tdm_slot()`. Board-facing parsing is done by `ab8500_codec_of_probe()` into `struct ab8500_codec_platform_data`.

## Control flow
Platform probe allocates `ab8500_codec_drvdata`, initializes a regmap with AB8500 audio-bank callbacks, stores private data, and registers the component plus two DAIs. Component probe parses DT properties, adds microphone-bias DAPM routes, configures analog microphone input style, selects earpiece common-mode voltage, resets/initializes the audio block through AB8500 sysctrl, overrides a few hardware defaults, disables the ANC configure input pin, and initializes the mutex.

DAI format setup validates provider/consumer mode, continuous versus gated clocking, protocol (`I2S`, `DSP_A`, `DSP_B`), bit and frame polarity, then updates `AB8500_DIGIFCONF*` fields. TDM setup validates slot width and slot count, programs interface word length and oversampling fields, then maps active TX/RX slots to DA/AD slot registers. Special cases allow 8-channel manual slot mapping through mixer controls.

## Dependencies
The driver depends on Linux platform-device infrastructure, ASoC component/DAI/DAPM/control APIs, regmap, ABX500/AB8500 MFD register access, AB8500 sysctrl, device tree helpers, and definitions in `ab8500-codec.h` plus platform data from `<linux/mfd/abx500/ab8500-codec.h>`.

## Integration points
It binds as platform driver `ab8500-codec`, registers DAI names `ab8500-codec-dai.0` and `ab8500-codec-dai.1`, and expects machine drivers to set DAI format/TDM slots and connect DAPM pins/routes. DT properties under `stericsson,*` choose analog mic bias/type and earpiece voltage. The regmap integrates with the AB8500 MFD audio bank rather than a standalone bus.

## Risks
The file is highly register-bit dense; regressions can silently break routing, gain, or clocking. TDM slot logic uses `ffs()`/`fls()` values after shifting masks, so off-by-one assumptions must match the AB8500 slot encoding macros. Only 48 kHz and 16-bit PCM are advertised, so format extension needs synchronized updates in the header, DAI ops, and hardware programming. DT parsing has a misspelled property name `stericsson,earpeice-cmv`, which is ABI-like once deployed. ANC/sidetone controls alter multi-register state and should be treated as sequencing-sensitive.

## Test/build signals
Compile coverage requires the AB8500 codec driver and its MFD dependencies enabled. Useful validation is a kernel build with ASoC and AB8500 MFD configs, probe logs for successful component registration, `aplay`/`arecord` format negotiation at 48 kHz S16_LE, `amixer` visibility of AB8500 controls, and DAPM route checks for board-specific microphone bias paths. Runtime tests should include I2S and DSP/TDM format setup, valid and invalid slot masks, and probe on DTs with and without optional mic/earpiece properties.
