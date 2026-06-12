# Research: sources/linux/sound/soc/codecs/mt6359-accdet.c

## Purpose

`mt6359-accdet.c` implements the MT6359 PMIC accessory-detect driver for ALSA SoC jack reporting. It initializes ACCDET and PMIC EINT hardware, parses board-specific headset/button thresholds from device tree, handles ACCDET and jack-detect interrupts, classifies headphone/headset/button state, and reports the result through `snd_soc_jack_report()`.

## Important APIs and Data Structures

The main state is `struct mt6359_accdet` from `mt6359-accdet.h`. This file uses its `regmap`, `dts_data`, capability bits, IRQ numbers, mutex, jack state fields, calibration voltage, work items, and workqueues. Capability bits local to this file describe PMIC EINT source selection, EINT number, trigger mode, supported key matrix, and fast-discharge features.

The exported API is `mt6359_accdet_enable_jack_detect()`. It maps four jack buttons to `KEY_PLAYPAUSE`, `KEY_VOLUMEDOWN`, `KEY_VOLUMEUP`, and `KEY_VOICECOMMAND`, stores the caller-provided `snd_soc_jack`, and publishes the current jack state.

Important internal APIs include `mt6359_accdet_parse_dt()` for device-tree configuration, `mt6359_accdet_init()` for initial ACCDET/PMIC programming, `accdet_set_debounce()` for state-specific debounce registers, `mt6359_accdet_irq()` for threaded IRQ handling, `mt6359_accdet_work()` for ACCDET state classification, and `mt6359_accdet_jd_work()` for plug-in/plug-out hardware transitions.

## Control Flow

Probe allocates `struct mt6359_accdet`, `struct dts_data`, and `struct pwm_deb_settings`, obtains the parent MT6397 regmap, parses the `accdet` child node, initializes the resource mutex, requests the main ACCDET IRQ and either EINT0 or EINT1 IRQ when configured, creates separate workqueues for ACCDET classification and jack-detect transitions, registers a component, initializes state to unplugged, runs `mt6359_accdet_init()`, and sends an initial jack report.

Device-tree parsing sets defaults for mic voltage, plug-out debounce, mic mode, EINT polarity, EINT source, detect mode, EINT number, trigger mode, external resistor use, comparator threshold, and key mode. Three-key, four-key, or CDD threshold arrays are copied into `dts_data` when present.

Hardware initialization toggles ACCDET sequence init, programs ACCDET and EINT debounce registers, resets ACCDET, configures micbias voltage and mic mode, sets PWM timing, and initializes EINT analog/digital behavior when PMIC EINT IRQ mode is used. `config_eint_init_by_mode()` handles EINT enable, ESD switch state, NCP pull-low, resistor mode, current detect, and comparator threshold. `config_digital_init_by_mode()` sets EINT PWM, stable signals, hardware mode, PWM enable, and inverter detection.

On interrupt, `mt6359_accdet_irq()` reads `ACCDET_IRQ_ADDR`. If the ACCDET bit is set, it clears and polls the IRQ bit, clears the top interrupt status, and queues `accdet_work`. Otherwise it clears EINT0/EINT1 bits, reads jack-detect status from `ACCDET_EINT0_MEM_IN_ADDR`, adjusts EINT settings for plug-in or plug-out, and queues `jd_work`.

`mt6359_accdet_jd_work()` handles plug transitions. Plug-in marks the jack as plugged, toggles sequence init, polls for completion, and enables ACCDET. Plug-out marks unplugged, restores debounce, disables ACCDET, clears internal jack/button state through `mt6359_accdet_recover_jd_setting()`, and recovers EINT settings for PMIC EINT mode. `mt6359_accdet_work()` reads the ACCDET state machine via `check_jack_btn_type()`, classifies headphone/headset/button state, and reports changes while plugged.

## Dependencies

The file depends on Linux OF, input key, workqueue, delay, module, platform-device, IRQ, regmap, MFD MT6397, ASoC component, and ASoC jack APIs. It includes `mt6359-accdet.h` for local data structures and jack masks, and `mt6359.h` for all MT6359 ACCDET/EINT register addresses and bitfields.

Runtime dependencies include an `accdet` child node under the parent PMIC OF node, a parent `mt6397_chip` with a valid regmap, platform IRQ resources, and a machine/component user that calls `mt6359_accdet_enable_jack_detect()` with an initialized `snd_soc_jack`.

## Integration Points

The platform driver name is `pmic-codec-accdet`, and it registers an ASoC component with no DAI. Machine codec code integrates by enabling jack detection through the exported `mt6359_accdet_enable_jack_detect()` symbol. Jack events are reported with `MT6359_ACCDET_JACK_MASK`, combining `SND_JACK_HEADPHONE`, `SND_JACK_HEADSET`, and four button bits.

The device-tree `accdet` child is the board integration contract. Properties such as `mediatek,pwm-deb-setting`, `mediatek,eint-use-ap`, `mediatek,eint-detect-mode`, `mediatek,eint-num`, `mediatek,eint-trig-mode`, `mediatek,key-mode`, `mediatek,three-key-thr`, and `mediatek,four-key-thr` directly change hardware programming and classification behavior.

## Risks

The IRQ handler and work items share state protected by `res_lock`, but work is queued while the interrupt path is still completing. Any future code must preserve locking and avoid sleeping in the wrong context. IRQ clearing relies on `regmap_read_poll_timeout()` within 1000 microseconds; if hardware does not clear promptly, the handler returns `IRQ_NONE` after partially handling the source.

Button classification depends on correctly ordered voltage thresholds. Missing four-key thresholds only logs a warning and leaves the copied threshold structure at allocation defaults, which can make button classification unreliable. `is_key_pressed()` derives a base value from `priv->jack_type & ~MT6359_ACCDET_BTN_MASK`, which only preserves non-button bits if `jack_type` is already a stable headphone/headset value.

EINT mode handling is heavily conditional on capability bits and `eint_detect_mode`. Unsupported combinations, AP GPIO EINT mode, bidirectional EINT mode, or missing IRQ resources may leave detection partially configured because this file mainly implements PMIC EINT0/EINT1 flows. Workqueues are created manually and there is no explicit remove path shown here to flush/destroy them after successful probe, so teardown behavior should be checked if this driver is unloaded.

## Test and Build Signals

Build signals are successful compilation with `CONFIG_SND_SOC_MT6359_ACCDET`, resolution of the exported `mt6359_accdet_enable_jack_detect()` symbol, and no missing MT6359 register macros from `mt6359.h`. Probe signals include successful `accdet` child-node parsing, valid parent regmap, successful IRQ requests, successful workqueue creation, and component registration.

Runtime validation should cover plug-in and plug-out IRQs through configured EINT0/EINT1, ACCDET state transitions for headphone versus headset, all configured button thresholds, repeated plug cycles, missing optional device-tree properties, wake/report behavior before and after `mt6359_accdet_enable_jack_detect()`, and error logging around IRQ-clear polling. Useful signals are correct `snd_soc_jack_report()` masks, no stuck ACCDET enable, balanced EINT setting recovery on unplug, and no stale button reports after plug-out.
