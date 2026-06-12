# Research: sources/linux/sound/soc/codecs/cpcap.c

## Purpose

`cpcap.c` is the ALSA SoC codec driver for the Motorola CPCAP audio block. It exposes two ASoC DAIs, `cpcap-hifi` for stereo playback and `cpcap-voice` for mono voice playback/capture, builds the DAPM graph for CPCAP microphones, DACs, PGAs, output muxes, headset paths, and manages headset/headphone and push-to-talk jack detection through CPCAP interrupt registers. The driver is a platform driver named `cpcap-codec` and expects the audio codec node to be a child of the parent CPCAP MFD device.

## Important APIs and Data Structures

The central private state is `struct cpcap_audio`, which holds the ASoC component, CPCAP parent `regmap`, vendor ID, cached voice clock/format state, the `VAUDIO` regulator, headset and MB2 IRQ numbers, and the `snd_soc_jack` object. Register programming is described through many CPCAP bit macros and the `cpcap_default_regs` table of `struct cpcap_reg_info` entries used by `cpcap_audio_reset()`.

The public ASoC surface is defined by `cpcap_snd_controls`, `cpcap_dapm_widgets`, `intercon`, and the `cpcap_dai[]` array. Important callbacks include `cpcap_hifi_hw_params()`, `cpcap_hifi_set_dai_sysclk()`, `cpcap_hifi_set_dai_fmt()`, `cpcap_hifi_set_mute()`, and their voice equivalents. Shared helpers include `cpcap_set_sysclk()`, `cpcap_set_samprate()`, `cpcap_dai_mux()`, and `cpcap_audio_reset()`.

Custom mixer callbacks are used because the hardware mux layout spans registers. `cpcap_output_mux_get_enum()` and `cpcap_output_mux_put_enum()` enforce a single selected source across voice, HiFi, and external playback registers. `cpcap_input_right_mux_*()` and `cpcap_input_left_mux_*()` translate ALSA enum values to non-contiguous `CPCAP_REG_TXI` bits. `cpcap_st_workaround()` applies vendor-specific test register writes around DAC/PGA power-up for ST CPCAP silicon.

## Control Flow

Probe starts in `cpcap_codec_probe()`, finds the child `audio-codec` OF node, assigns it to the platform device, and registers the component and two DAIs. `cpcap_soc_probe()` allocates `struct cpcap_audio`, obtains the `VAUDIO` regulator, creates the headset jack, gets the parent regmap, reads the CPCAP vendor, requests the `hs` and `mb2` threaded IRQs, resets audio registers to defaults, runs initial headset detection, and enables IRQ wake.

Playback/capture setup flows through DAI callbacks. `set_sysclk` validates clock ID and one of the supported input frequencies, writes the clock source and clock frequency fields, and for voice enables the CDC PLL selector. `hw_params` programs sample-rate bits and asserts clock-tree reset bits, then waits and verifies they self-clear. `set_fmt` programs provider/slave, inversion, and I2S/network-mode bits. HiFi supports I2S and a fallback network slot mode. Voice supports I2S or network mode and records `codec_format`.

Voice TDM setup is special: `cpcap_voice_set_tdm_slot()` writes TX/RX timeslot fields, derives a sample rate from `slot_width * 1000`, then calls `cpcap_voice_call()` when the primitive call pattern `tx_mask == 0`, `rx_mask == 1`, and `slot_width == 8` is detected. The voice call path changes VAUDIO mode, microphone muxing and bias, loudspeaker enable bits, CDC PGA/routing, digital mute, HPF, CDC RX, and CDC clock state without requiring normal CPU-driven stream routing.

Jack handling is IRQ-driven. `cpcap_hs_irq_thread()` detects insertion or removal using `CPCAP_REG_INTS1`, enables MB2/PTT support and headset charge pump during detection, switches `VAUDIO` regulator mode, reads PTT and MB2 status to classify headphones versus headset, and reports `SND_JACK_HEADPHONE`, `SND_JACK_MICROPHONE`, and button state. `cpcap_mb2_irq_thread()` handles microphone/button state once a headset is present.

## Dependencies

The file depends on the Linux platform driver, module, regulator, input, regmap, and ASoC frameworks. It consumes CPCAP MFD definitions from `<linux/mfd/motorola-cpcap.h>`, including register numbers, vendor constants, and `cpcap_get_vendor()`. It also relies on parent-device regmap ownership, named IRQ resources `hs` and `mb2`, an OF child node named `audio-codec`, and a regulator named `VAUDIO`.

## Integration Points

The driver integrates with machine drivers through DAI names `cpcap-hifi` and `cpcap-voice` and stream names `HiFi Playback`, `Voice Playback`, and `Voice Capture`. Board routing uses the DAPM endpoint names such as `MICR`, `HSMIC`, `MICL`, `EXTR`, `EXTL`, `EP`, `SPKR`, `SPKL`, `HSR`, and `HSL`. Headset state is reported through an ALSA jack named `Headphones`, with button 0 mapped to `KEY_MEDIA`.

The component driver registers controls for HiFi, voice, external playback volume, microphone gain, phase inversion, and DAPM muxes. Runtime audio power sequencing goes through DAPM supplies and the component `set_bias_level()` callback, which keeps `VAUDIO` in normal mode while a microphone is present so PTT detection continues working.

## Risks

The voice call detection is explicitly described as primitive and only checks masks and slot width; additional call modes or Bluetooth/headset variants could be misclassified. The DAI format callbacks invert clock bits after interpreting the requested inversion, which is hardware-specific and easy to regress if refactored without hardware knowledge. `cpcap_set_samprate()` depends on reset bits self-clearing after a fixed delay and returns `-EIO` if the hardware does not clear them.

Headset classification depends on register polarity and timing. `cpcap_hs_irq_thread()` sleeps for PTT settle time and toggles charge-pump and regulator modes in the IRQ thread, so incorrect IRQ configuration or regulator behavior can affect jack detection. The output mux callbacks must keep three routing registers mutually exclusive; enabling multiple hardware switch bits is documented to produce no audio. The ST workaround writes test registers around power-up and is gated only by vendor ID, so vendor detection must be reliable.

## Test and Build Signals

Build coverage comes from compiling the `cpcap-codec` platform driver with ASoC, CPCAP MFD, regmap, regulator, input, and OF platform support. Useful runtime signals are successful registration of two DAIs, successful `cpcap_audio_reset()` completion, no `reset self-clear failed` logs during stream startup, correct DAPM route activation, and jack logs for headphone/headset insertion and removal. Hardware testing should exercise HiFi playback at all supported 8 kHz to 48 kHz rates, voice playback/capture, TDM voice-call mode, output mux exclusivity, microphone gain controls, and headset button detection.
