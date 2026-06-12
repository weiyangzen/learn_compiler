# Research: sources/linux/sound/soc/codecs/wcd-mbhc-v2.h

## Purpose

`wcd-mbhc-v2.h` defines the public contract for Qualcomm WCD multi-button headset control v2. It gives codec drivers a register-field abstraction, configuration structure, callback table, IRQ-id structure, enums for plug/events/detection modes, and exported function prototypes or stubs.

## Important APIs and Data Structures

- `enum wcd_mbhc_field_function` lists logical MBHC hardware fields such as detection enables, plug type bits, FSM controls, button results, ADC controls/results, moisture status, OCP status, and micbias vout.
- `WCD_MBHC_FIELD()` initializes a logical field with a register and mask.
- `struct wcd_mbhc_config` carries button thresholds, headset/headphone thresholds, mono/stereo and Type-C flags, micbias selections, moisture settings, switch polarity, and optional ground/mic swap callback.
- `struct wcd_mbhc_intr` stores IRQ numbers for switch, button press/release, ADC insertion/removal, and headphone left/right OCP.
- `struct wcd_mbhc_cb` is the codec-specific callback table for bias, clock, micbias, impedance, button thresholds, pull-up/down, moisture, ANC state, and related operations.
- Public APIs initialize/deinitialize MBHC, start/stop detection, parse DT data, report Type-C plug changes, get/set headphone type, get impedance, and notify MBHC about codec events.

## Control Flow

Codec drivers build a field table using `WCD_MBHC_FIELD()`, populate callbacks and interrupt ids, call `wcd_mbhc_init()`, parse or provide `struct wcd_mbhc_config`, then call `wcd_mbhc_start()` with an ASoC jack. During runtime, codec DAPM or bias events call `wcd_mbhc_event_notify()`, Type-C glue may call the Type-C report helpers, and teardown calls `wcd_mbhc_stop()` and `wcd_mbhc_deinit()`.

## Dependencies

The header includes `<sound/jack.h>` for jack bit definitions and uses ASoC component/device types through forward usage in prototypes. Full functionality is conditional on `CONFIG_SND_SOC_WCD_MBHC`; otherwise inline stubs compile consumers without the MBHC implementation.

## Integration Points

- `wcd-mbhc-v2.c` implements the enabled API.
- WCD codec drivers supply hardware-specific register fields and callbacks, allowing the common MBHC logic to avoid direct codec register names.
- Machine drivers and jack framework integration consume the reported `SND_JACK_*` states and button masks.
- Device tree parsing uses Qualcomm `qcom,mbhc-*` properties to fill the config thresholds and switch polarity.

## Risks

- The callback table has many optional hooks and a few required hooks; missing a callback can silently disable a feature or change the detection algorithm.
- The disabled stubs are not behaviorally identical to enabled code: `wcd_mbhc_start()` returns success while most other operations fail or no-op, which can hide missing Kconfig coverage.
- `WCD_MBHC_KEYCODE_NUM` and `WCD_MBHC_DEF_BUTTONS` are both eight; changing one without the other could desynchronize button threshold/key handling.
- Several enum values are documented as direct register mappings, so reordering them would break hardware programming.

## Test and Build Signals

Build should cover both `CONFIG_SND_SOC_WCD_MBHC=y/m` and disabled configurations. Runtime validation should ensure field tables cover every logical field used by a target codec, required callbacks are present, DT thresholds are parsed into millivolts, Type-C and non-Type-C detection paths initialize different pull-up/debounce settings, and jack/button reports match the configured thresholds.
