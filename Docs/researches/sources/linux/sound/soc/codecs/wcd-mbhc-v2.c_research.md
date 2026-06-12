# Research: sources/linux/sound/soc/codecs/wcd-mbhc-v2.c

## Purpose

`wcd-mbhc-v2.c` implements Qualcomm WCD multi-button headset control version 2. It detects mechanical insertion/removal, classifies headset/headphone/lineout/ground-mic-swap accessories using ADC measurements, reports jack and button events to ASoC, handles Type-C analog mux notifications, coordinates micbias/current-source state, computes/stores impedance when supported, and handles headphone over-current interrupts.

## Important APIs and Data Structures

- `struct wcd_mbhc` is the private runtime state: device/component, jack, config, callbacks, IRQ ids, register field table, work items, mutex, button state, current plug type, thresholds, flags, impedance, headset type, and detection logic.
- `wcd_mbhc_init()` allocates state, validates required callbacks, initializes work and lock state, and requests mechanical, button, ADC insert/remove, and HPH OCP threaded IRQs.
- `wcd_mbhc_start()` attaches configuration and jack objects, then initializes hardware detection.
- `wcd_mbhc_stop()` clears plug state and disables OCP IRQs; `wcd_mbhc_deinit()` frees IRQs, cancels work, and releases memory.
- `wcd_mbhc_event_notify()` updates MBHC current source/micbias behavior around micbias and headphone PA events.
- `wcd_mbhc_typec_report_plug()` and `wcd_mbhc_typec_report_unplug()` drive detection when analog audio arrives through a Type-C mux.
- `wcd_dt_parse_mbhc_data()` parses jack switch polarity, headset/headphone voltage thresholds, and button thresholds from device tree.
- Field access is abstracted by `wcd_mbhc_write_field()` and `wcd_mbhc_read_field()` over the codec-provided `struct wcd_mbhc_field` map.

## Control Flow

Initialization requests all IRQs, disables ADC insert/remove IRQs until needed, and leaves OCP IRQs requested. `wcd_mbhc_start()` programs pull-up, switch polarity, debounce, bias, optional clock, HS_VREF, and button thresholds under runtime PM.

A mechanical switch IRQ schedules `mbhc_plug_detect_fn()`. On insertion, it enables bias, marks switch handling active, cancels pending correction work, toggles mechanical detection type, optionally ramps micbias, then starts ADC-based classification by enabling MICBIAS2 and scheduling `wcd_correct_swch_plug()`. That worker takes runtime PM, masks ADC-complete IRQs, checks for cross connection, reads ADC values, applies headset/headphone/lineout thresholds, loops for up to three seconds to handle slow insertion and special headset cases, reports the final jack type, updates detection-done/FSM source bits, restores pull-down and micbias state, and drops runtime PM.

On removal, the same work path disables the FSM/current source, disables ADC insert/remove IRQs, restores electrical detection fields, and reports unplug for the active jack type. Button press/release IRQs filter fake/too-early events, read the button-result field, schedule delayed reporting for long press, and report press/release masks through `snd_soc_jack_report()`. OCP IRQs log the affected side and restart the OCP FSM.

## Dependencies

This file depends on ASoC component and jack APIs, Linux IRQ, workqueue, mutex, runtime PM, delay, bit operations, device tree parsing, and the register-field/callback/config declarations in `wcd-mbhc-v2.h`. Hardware-specific register addresses are intentionally supplied by the codec driver through a field table.

## Integration Points

- Codec drivers provide `struct wcd_mbhc_cb` callbacks for bias, clock, micbias, button thresholds, pull-up/down, ground detection, moisture detection, impedance, and optional codec-specific behavior.
- Machine or codec glue supplies `struct snd_soc_jack` to receive `SND_JACK_HEADSET`, `SND_JACK_HEADPHONE`, `SND_JACK_LINEOUT`, and button reports.
- Device tree properties tune switch polarity and voltage thresholds.
- Type-C analog mux drivers can call the exported Type-C plug/unplug functions when physical detection is external to the codec.

## Risks

- IRQ handlers and work items share many state flags; most but not all paths are protected by `mbhc->lock`, so ordering around Type-C reports, switch IRQs, and correction work needs careful testing.
- `wcd_mbhc_stop()` dereferences `mbhc` and IRQ ids without NULL checks, unlike several other public APIs.
- `wcd_mbhc_get_impedance()` assumes non-NULL output pointers and returns `-EINVAL` until both cached impedance values are nonzero.
- ADC measurement paths depend on timely hardware completion; repeated timeout failures return `-EINVAL` and can leave accessory classification unresolved.
- Cross-connection correction can call a board `swap_gnd_mic()` callback; incorrect board polarity or callback behavior can misreport accessories.
- Missing DT button thresholds fall back all eight high thresholds to 500 mV, but `btn_low` defaults are not filled by this parser.

## Test and Build Signals

Build should cover the enabled `CONFIG_SND_SOC_WCD_MBHC` path, exported symbols, IRQ/workqueue APIs, and the disabled-header stubs. Runtime tests should cover insert/remove for headset, headphone, high-impedance lineout, ground/mic swap, Type-C mux plug/unplug, short and long button presses, fake removal rejection, ADC timeout handling, OCP IRQ restart, micbias transitions during recording, and deinit with all pending work canceled.
