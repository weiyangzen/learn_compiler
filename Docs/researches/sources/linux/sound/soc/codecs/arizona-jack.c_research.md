# Research: sources/linux/sound/soc/codecs/arizona-jack.c

## Purpose

`arizona-jack.c` implements jack, headset microphone, button, lineout/headphone, and headphone impedance detection support for Wolfson/Cirrus Arizona codecs. It is a shared ASoC helper for Arizona codec drivers rather than a standalone codec driver: exported probe/remove/set-jack functions wire platform data, GPIOs, regulators, IRQ handlers, delayed work, MICD, HPDET, DAPM mic-bias control, and jack reporting together.

The code supports several Arizona hardware generations with different MICD clamp and HPDET IP revisions.

## Important APIs/Data Structures

- Default MICD configuration:
  - `micd_default_modes` alternates accessory-detect source/bias/GPIO polarity.
  - `micd_default_ranges` maps impedance thresholds to `BTN_0` through `BTN_5`.
  - `arizona_micd_levels` maps hardware level indexes to impedance thresholds.
- HPDET conversion tables:
  - `arizona_hpdet_b_ranges` converts HPDET revision 1 DAC values to ohms.
  - `arizona_hpdet_c_ranges` bounds HPDET revision 2 range selection.
- Exported APIs:
  - `arizona_jack_codec_dev_probe()` initializes regulator, mutex, work items, hardware-version flags, MICD modes, GPIOs, and pdata-derived configuration.
  - `arizona_jack_codec_dev_remove()` releases optional GPIOs.
  - `arizona_jack_set_jack()` enables or disables jack detection for an ASoC component.
- IRQ/work handlers include `arizona_jackdet()`, `arizona_micdet()`, `arizona_hpdet_irq()`, `arizona_hpdet_work()`, `arizona_micd_detect()`, and `arizona_micd_timeout_work()`.
- Helper paths manage MICD start/stop, HP output clamp, mic-bias pulsing, polarity mode switching, HPDET reads, accessory ID, and button reporting.

## Control Flow

`arizona_jack_codec_dev_probe()` optionally reads firmware properties into `arizona->pdata`, obtains `MICVDD`, initializes locking and delayed work, sets hardware-specific flags such as `micd_clamp` and `hpdet_ip_version`, chooses default or pdata MICD modes, programs optional GP switch settings, and obtains microphone-polarity and HPDET-ID GPIOs from the parent MFD device.

`arizona_jack_set_jack()` with a non-null jack calls `arizona_jack_enable_jack_detect()`. Enable programs MICD timing/rate/debounce, validates and installs MICD button ranges, sets threshold registers, configures MICD clamp and GPIO5 use when needed, sets initial polarity mode, requests rise/fall jack IRQs plus MICDET and HPDET IRQs, enables 32 kHz clocking, enables analog jack detect, and puts MICVDD into bypass.

On jack insertion, `arizona_jackdet()` reports `SND_JACK_MECHANICAL`, resets detection state, and starts either MICD or delayed HPDET accessory ID depending on `hpdet_acc_id`. On removal it stops MICD, clears stored HPDET results, clears jack/headset/button reports, waits for any unabortable HPDET operation, and restores debounce.

MICD start enables runtime PM and MICVDD, applies revision-A workarounds, selects MIC or ADC accessory mode, pulses the appropriate DAPM mic-bias widget, and enables MICD. MICD IRQs queue or run `arizona_micd_detect()`, which chooses between initial mic/headphone detection and button reading. High impedance during detection indicates microphone, lower ranges can trigger polarity flips, and button levels map to `SND_JACK_BTN_*` reports.

HPDET starts by stopping MICD, clamping headphone outputs, setting accessory-detect mode, and polling HPDET. The HPDET IRQ converts hardware readings to ohms, optionally performs accessory ID with a second measurement/GPIO, reports headphone vs lineout based on impedance, unclamps outputs, and restarts MICD if a microphone is present.

Disabling jack detection frees IRQs, cancels delayed work, disables MICD and MICVDD if active, clears clamp/jack-detect registers, disables the 32 kHz clock, and drops the jack pointer.

## Dependencies

- Arizona MFD core, pdata, and register definitions from `linux/mfd/arizona/*` and `dt-bindings/mfd/arizona.h`.
- Private codec state from `arizona.h`.
- ALSA SoC DAPM and jack APIs, Linux input key codes, IRQ, GPIO descriptor, regulator, runtime PM, workqueue, and device property APIs.
- Regmap access to Arizona hardware registers and Arizona IRQ helper APIs.

## Integration Points

- Arizona codec component drivers call `arizona_jack_codec_dev_probe()` during codec setup and `arizona_jack_set_jack()` when the machine driver supplies or clears an `snd_soc_jack`.
- Firmware properties prefixed `wlf,` configure HPDET channel, MICD debounce/rate/dbtime/timeout, forced micbias, software compare, jack detect inversion, GPIO5 clamp behavior, GP switch, and MICD polarity configs.
- Jack reporting integrates with ALSA `snd_soc_jack_report()` for mechanical, microphone, headphone, lineout, and button masks.
- DAPM mic-bias widgets named `MICBIAS1`, `MICBIAS2`, `MICBIAS3`, or `MICVDD` are force-enabled/pulsed during detection.
- The helper coordinates with Arizona runtime PM, `MICVDD`, headphone output enable state, and shared DAPM mutex state.

## Risks

- Detection is highly stateful and races are managed with `info->lock`, delayed-work cancellation, and runtime PM references; new paths must preserve those ordering rules.
- HPDET cannot always be aborted on removal, so removal waits for completion; incorrect changes can allow stale HPDET results after reinsertion.
- MICD polarity flipping is bounded by `micd_num_modes * 10`; bad firmware configs can delay detection or misclassify accessories.
- MICD range tables must be sorted and no more than six buttons can be reported through `snd-jack`; invalid pdata is rejected.
- Hardware-specific clamp and HPDET IP-version handling differs by codec type/revision, making untested revisions risky.
- Regulator bypass/enable reference handling is subtle: MICD start/stop and HPDET paths must balance runtime PM and MICVDD operations.

## Test/Build Signals

- Build should resolve exported symbols, Arizona register macros, IRQ helper APIs, and DAPM/jack APIs.
- Probe tests should exercise pdata and firmware property parsing, MICD config parsing, regulator acquisition, and optional GPIO acquisition.
- Jack insertion/removal tests should verify mechanical reports, debounce behavior, MICD start/stop, and cleanup of button/headphone/mic reports.
- Headset tests should validate mic detection, polarity flipping, button threshold mapping, and button release reports.
- HPDET tests should validate all configured IP versions, impedance conversion, lineout threshold reporting, clamp/unclamp sequencing, and stale-result suppression on removal.
