# Research: sources/linux/include/sound/da7219-aad.h

## Purpose
`da7219-aad.h` defines platform data for DA7219 accessory/headset auto-detection. It parameterizes mic-bias pulsing, button timing, impedance thresholds, insertion/removal debounce, detection polarity, averaging, and ADC repeat behavior.

## Important APIs/Data Structures
Enums cover `da7219_aad_micbias_pulse_lvl`, `da7219_aad_btn_cfg`, `da7219_aad_mic_det_thr`, `da7219_aad_jack_ins_deb`, `da7219_aad_jack_ins_det_pty`, `da7219_aad_jack_det_rate`, `da7219_aad_jack_rem_deb`, `da7219_aad_btn_avg`, and `da7219_aad_adc_1bit_rpt`. `struct da7219_aad_pdata` contains the IRQ, mic-bias pulse parameters, detection thresholds, debounce/rate settings, four button threshold bytes, and averaging/repeat settings.

## Control Flow
No code runs here. The implied driver sequence is to request/use `irq`, configure AAD thresholds and debounce values, pulse mic bias as requested, then report jack and button state changes based on the programmed ADC/detection behavior.

## Dependencies
The header assumes kernel integer types (`u32`, `u8`) are visible from the includer. It does not include those definitions itself. The numeric enum values are coupled to the DA7219 AAD register encoding.

## Integration Points
This file connects board-level headset electrical policy to DA7219 jack detection and ALSA jack/button reporting. It is also referenced by `da7219.h` through the `struct da7219_pdata.aad_pdata` pointer.

## Risks
Button thresholds are raw bytes and must remain ordered consistently with the hardware's A/D, D/B, B/C, and C/mic threshold scheme. Incorrect debounce/rate choices can cause missed or repeated jack/button events. `irq` ownership and wake behavior must be coordinated with the main DA7219 platform data.

## Test/Build Signals
Build signals are successful DA7219 AAD compilation with the expected integer types. Runtime signals include stable plug/unplug reporting, correct CTIA/OMTP or mic detection behavior as implemented by the driver, and distinct button events across the configured threshold ranges.
