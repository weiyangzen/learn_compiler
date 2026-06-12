# Research: sources/linux/sound/soc/codecs/msm8916-wcd-analog.c

## Purpose
This file implements the analog PMIC side of the Qualcomm PM8916/MSM8916 WCD codec. It controls analog inputs/outputs, micbias, PDM-facing DAIs, regulators, and MBHC headset/button detection for the `"qcom,pm8916-wcd-analog-codec"` platform device.

## Important APIs/Data Structures
`struct pm8916_wcd_analog_priv` holds PMIC revision, codec version, MBHC state, MCLK pointer, component pointer, two bulk regulators, jack pointer, jack polarity flags, button voltage thresholds, micbias capacitor modes, and configured micbias voltage. The component driver `pm8916_wcd_analog` exposes ADC volume controls, DAPM widgets/routes, and `.set_jack`. The DAI array exposes `pm8916_wcd_analog_pdm_rx` playback and `pm8916_wcd_analog_pdm_tx` capture. MBHC handlers are `pm8916_mbhc_switch_irq_handler()`, `mbhc_btn_press_irq_handler()`, and `mbhc_btn_release_irq_handler()`.

## Control Flow
Platform probe allocates state, parses DT properties, acquires regulators, requests MBHC switch and optional button IRQs, stores driver data, and registers the component. Component probe enables supplies, attaches the parent regmap, reads revision/subtype, resets digital and analog blocks, writes codec defaults, releases digital reset, and initializes MBHC detection. DAPM events sequence micbias, ADC startup, speaker PA, and earpiece PA with register updates and delays. MBHC setup configures insertion/removal detection, debounce, jack polarity, button thresholds, interrupt masks, and state flags. IRQ handlers translate switch and button result registers into ALSA jack reports.

## Dependencies
The driver depends on platform devices, device tree, parent PMIC regmap, regulator bulk APIs, threaded IRQs, ASoC, PCM definitions, TLV controls, and ALSA jack reporting. It assumes the parent PMIC device supplies the shared register map covering `CDC_D_*` and `CDC_A_*` address ranges.

## Integration Points
The analog DAPM graph bridges `"PDM Playback"`/`"PDM Capture"` to analog endpoints `EAR`, `HPH_L`, `HPH_R`, `SPK_OUT`, `AMIC1`, `AMIC2`, and `AMIC3`. It pairs with the digital MSM8916 WCD driver through PDM endpoints and shared clock/control registers. Device-tree properties configure micbias capacitors, micbias voltage, headset jack polarity, and MBHC button threshold arrays. Machine drivers use `.set_jack` to attach an ALSA jack object.

## Risks
Button detection is disabled if either MBHC threshold array is missing. Headphone-vs-headset classification relies on a BTN0 release race around insertion, so IRQ ordering matters. Many analog event sequences contain fixed delays and magic register values. Component probe enables regulators and remove disables them, so failure after regulator enable must be covered by component lifecycle semantics. `pm8916_wcd_analog_enable_adc()` handles `CDC_A_TX_3_EN` via the TX2 serial mux, which is intentional for this codec path but easy to misread.

## Test/Build Signals
Build requires ASoC, regulators, regmap, jack support, and platform/OF support. Runtime signals include regulator enable success, parent regmap availability, component registration, MBHC IRQ requests, jack insertion/removal reports, button reports, and DAPM activation of PDM RX/TX paths. Useful tests include DT missing-threshold behavior, micbias voltage programming, headset/headphone insertion/removal, button press/release, and playback through earpiece/headphone/speaker routes.
