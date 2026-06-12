# Research: sources/linux/drivers/hid/hid-haptic.c

## Purpose
`hid-haptic.c` implements shared HID haptic support for devices that expose the HID Haptics page, especially pressure-pad/touchpad style devices. It discovers haptic feature/input fields, maps HID haptic waveforms into Linux `FF_HAPTIC` effects, switches between device-autonomous and host-triggered modes, and sends manual trigger reports from a workqueue.

## Important APIs/data structures
The implementation uses `struct hid_haptic_device`, `struct hid_haptic_effect`, and the public declarations in `hid-haptic.h`. Exported functions include feature/input mapping helpers, input-configuration helper, initialization, and pressure accounting helpers. Internal helpers parse auto-trigger fields into waveform/duration maps, fill manual-trigger output buffers, switch auto-trigger mode, upload/play/erase FF effects, and destroy allocated FF state.

## Control flow
During HID parse, caller drivers pass haptic feature and input usages to the exported mapping helpers. `hid_haptic_feature_mapping()` records the auto-trigger report/default and discovers maximum waveform/duration ordinals. `hid_haptic_input_mapping()` records the manual-trigger report and suppresses direct mapping. `hid_haptic_input_configured()` marks touchpads with both reports as pressure pads. `hid_haptic_init()` allocates waveform/duration maps, parses auto-trigger fields, finds the touchpad input device, allocates per-effect report buffers and a stop-effect buffer, creates an input FF device, installs upload/playback/erase/destroy callbacks, and pins the module/device. Runtime upload validates vendor waveforms, resolves a waveform ordinal, fills the report buffer, and may switch to host mode for press/release waveforms. Playback queues work that sends a stop report before the requested effect, or sends the stop effect for value zero.

## Dependencies
The file depends on HID haptics usage constants from HID headers, input multitouch/force-feedback APIs, workqueues, mutexes, allocation helpers, module reference counting, and report-buffer helpers such as `hid_alloc_report_buf()` and `hid_output_report()`.

## Integration points
This file exports symbols for other HID drivers that want haptic support. Its user-visible integration is an input force-feedback device with `FF_HAPTIC` effects attached to a touchpad input device. It also sets `INPUT_PROP_PRESSUREPAD` when the device has the required auto/manual haptic reports.

## Risks
The code assumes caller drivers collect feature/input mapping data before `hid_haptic_init()`. Missing auto-trigger or manual-trigger reports can lead to invalid initialization if callers do not gate usage correctly. `fill_effect_buf()` writes `field->value[j]` while iterating `field->maxusage`, so report descriptors with unusual report_count/maxusage relationships need care. `hid_haptic_erase()` appears structured around a default `WAVEFORMNONE` effect, so press/release reset behavior depends on effect state expectations outside this file. Workqueue playback serializes with `manual_trigger_mutex`, but queued effects can still outlive user requests until destroyed.

## Test/build signals
Build requires `CONFIG_HID_HAPTIC` for real functions; otherwise inline stubs from the header are used. Runtime validation should check haptic feature discovery, pressure-pad property setting, FF_HAPTIC upload/playback/erase, vendor waveform validation, host/device mode switching, and cleanup through `ff->destroy`. Failure tests should cover allocation failures at each init stage, mismatched waveform/duration list sizes, missing touchpad input, and raw/output report fallback in `play_effect()`.
