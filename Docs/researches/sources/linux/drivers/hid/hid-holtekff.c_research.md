# Research: sources/linux/drivers/hid/hid-holtekff.c

## Purpose
`hid-holtekff.c` adds force-feedback rumble support for Holtek On Line Grip based gamepads. It translates Linux `FF_RUMBLE` effects into the device's 7-byte command protocol.

## Important APIs/data structures
`struct holtekff_device` stores the output `hid_field`. The file defines known command buffers for starting effect 1 and stopping all effects. `holtekff_send()` copies a 7-byte command into the output field and sends `HID_REQ_SET_REPORT`. `holtekff_play()` encodes left/right motor enable bits and a combined magnitude nibble.

## Control flow
Probe parses HID and starts hardware with default FF disabled, then calls `holtekff_init()` when `CONFIG_HOLTEK_FF` is enabled. Initialization finds the first input and first output report, requires exactly seven output values, sends two stop-all initialization commands, and creates a memless FF device. Playback sends stop-all when both magnitudes are zero; otherwise it sends effect parameters and a start-effect command.

## Dependencies
The driver depends on HID core, input force-feedback, allocation helpers, and `hid-ids.h` for Holtek IDs. The force-feedback implementation is compiled only under `CONFIG_HOLTEK_FF`; otherwise initialization is a no-op.

## Integration points
It registers as `holtek` for `USB_VENDOR_ID_HOLTEK` and `USB_DEVICE_ID_HOLTEK_ON_LINE_GRIP`. Userspace integration is through `FF_RUMBLE` on the input device.

## Risks
The command protocol is partially documented in comments and hard-coded. The device accepts one magnitude, so strong/weak magnitudes are summed and clipped, losing independent motor strength. `holtek_probe()` ignores `holtekff_init()` failure, allowing input to work without FF. Output-report layout must exactly match seven bytes.

## Test/build signals
Build should cover both `CONFIG_HOLTEK_FF` enabled and disabled. Runtime validation includes `FF_RUMBLE` presence, stop-all initialization commands, rumble start/stop behavior, and graceful handling of missing/invalid output reports.
