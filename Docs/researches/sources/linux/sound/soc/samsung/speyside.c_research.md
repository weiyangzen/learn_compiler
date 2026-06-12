# Research: sources/linux/sound/soc/samsung/speyside.c

## Purpose
This file is the ALSA SoC machine driver for the Wolfson/Samsung Speyside audio board. It binds the Samsung I2S CPU DAI, WM0010 DSP, WM8996 codec, WM1250 baseband interface, and WM9081 auxiliary speaker amplifier into one `snd_soc_card` with DAPM routes, jack detection, suspend behavior, and board-specific clock policy.

## Important APIs/Data Structures
The central objects are `speyside_dai[]`, `speyside_aux_dev[]`, `speyside_codec_conf[]`, and the `speyside` `struct snd_soc_card`. DAI links use `SND_SOC_DAILINK_DEFS()` and `SND_SOC_DAILINK_REG()` for CPU-DSP, DSP-CODEC, and baseband links. Board controls are DAPM pin switches; widgets model headphones, microphones, and the speaker; routes connect WM8996 pins, WM9081 prefixed pins, and headset mic bias paths.

Codec-specific APIs are used for setup: `snd_soc_dai_set_sysclk()`, `snd_soc_dai_set_pll()`, `snd_soc_component_set_sysclk()`, `wm8996_detect()`, and `snd_soc_card_jack_new_pins()`. A `gpiod_lookup_table` maps the legacy hardcoded WM8996 GPIO to a consumer named `hp-sel`, which is then requested as `speyside_hpsel_gpio`.

## Control Flow
`speyside_probe()` assigns `card->dev`, installs the GPIO lookup table with a devm cleanup action, and registers the card. Link initialization configures the WM0010 clock at 24.576 MHz and initially configures WM8996 from the 32.768 kHz MCLK2 source. WM8996 init also requests the headphone-selection GPIO, creates the headset jack, and hands jack polarity updates to `wm8996_detect()`.

Bias-level callbacks switch WM8996 between a low-power 32.768 kHz MCLK2 standby state and an FLL-derived 24.576 MHz active state. `speyside_set_polarity()` flips the stored polarity, drives the GPIO, and resynchronizes DAPM so the conditional `speyside_get_micbias()` route selects MICB1 or MICB2 correctly.

## Dependencies
The driver depends on ASoC core headers, DAPM, jack support, GPIO consumer/machine APIs, the platform bus, and the WM8996/WM9081 codec headers. It assumes board devices with names such as `samsung-i2s.0`, `spi0.0`, `wm8996.1-001a`, `wm1250-ev1.1-0027`, and `wm9081.1-006c` exist.

## Integration Points
The platform driver name and module alias are `speyside`, matching legacy platform-device registration. The aux-device entry adds the WM9081 speaker amplifier with a `Sub` name prefix, and the codec-to-codec DSP-CODEC link supplies fixed 48 kHz, stereo, 32-bit parameters. `late_probe()` marks key endpoints as `ignore_suspend` so headphone, microphones, speakers, and WM1250 paths can remain available during system suspend.

## Risks
The code relies on fixed DAI-link indices when retrieving the WM8996 runtime from bias callbacks; link reordering would break clock management. The GPIO lookup is a compatibility bridge for legacy global GPIO numbering, so incorrect device naming or GPIO offsets would misroute headset polarity. Conditional mic-bias routing depends on `speyside_jack_polarity` being synchronized with WM8996 jack detection.

## Test/Build Signals
Build coverage comes from compiling this platform driver with the Samsung ASoC and Wolfson codec dependencies enabled. Runtime signals include successful `devm_snd_soc_register_card()`, correct FLL transitions on DAPM bias changes, jack button/headset reports from WM8996 detection, and DAPM routes resolving with `fully_routed = true`.
