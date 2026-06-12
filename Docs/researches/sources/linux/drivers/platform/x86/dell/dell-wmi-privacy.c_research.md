# Research: sources/linux/drivers/platform/x86/dell/dell-wmi-privacy.c

## Purpose
This driver handles Dell hardware privacy features exposed through WMI, including microphone mute acknowledgment, camera shutter switch state, supported privacy capability reporting, and integration with Dell WMI hotkey event processing.

## Important APIs/data structures
`struct privacy_wmi_data` stores the WMI device, input device, LED class device, supported feature bitmask, last status, and list node. `dell_wmi_keymap_type_0012` maps privacy event scancodes to `KEY_MICMUTE` and `SW_CAMERA_LENS_COVER`. Exported functions include `dell_privacy_has_mic_mute()` and `dell_privacy_process_event()`.

## Control flow
The registered WMI driver probes the privacy GUID, queries current status from a binary MOF buffer, builds a sparse keymap filtered by supported features, reports initial camera-cover state, registers an input device, and creates a micmute LED if audio privacy exists. Dell WMI base calls `dell_privacy_process_event()` for event type `0x0012`; this updates last status and reports input key/switch events. The micmute LED callback evaluates EC method `ECAK` to acknowledge software mute handling to firmware.

## Dependencies
It depends on WMI block queries, ACPI EC access, input sparse keymaps, LED class support, mutex/list infrastructure, and `dell-wmi-privacy.h` exports.

## Integration points
`dell-wmi-base.c` registers/unregisters this WMI driver and delegates privacy WMI events to it. The audio stack can drive the `dell-privacy::micmute` LED through the `audio-micmute` trigger, which produces the EC acknowledgment.

## Risks
The status block must be exactly 8 bytes. Only the first privacy device in the global list is used by exported helpers. The EC acknowledgment path depends on an EC handle and `ECAK` method being present.

## Test/build signals
Runtime validation includes sysfs attributes `dell_privacy_supported_type` and `dell_privacy_current_state`, input events for micmute/camera cover, and successful registration of `dell-privacy::micmute` on systems with microphone privacy.
