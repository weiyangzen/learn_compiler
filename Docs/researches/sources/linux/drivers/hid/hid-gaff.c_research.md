# Research: sources/linux/drivers/hid/hid-gaff.c

## Purpose
`hid-gaff.c` adds force-feedback rumble support for GreenAsia USB joystick devices with product ID `0x0012`. It suppresses the default HID force-feedback connection and installs a memless input force-feedback callback that emits the device-specific output report sequence.

## Important APIs/data structures
`struct gaff_device` stores the selected HID output report. `hid_gaff_play()` converts `FF_RUMBLE` strong and weak magnitudes from 16-bit input-layer units into byte-sized device values and writes two report frames through `hid_hw_request()`. `gaff_init()` finds the first HID input device and first output report, validates that the first field has at least six values, allocates state, sets `FF_RUMBLE`, and calls `input_ff_create_memless()`.

## Control flow
`ga_probe()` parses the HID descriptor, starts HID with `HID_CONNECT_DEFAULT & ~HID_CONNECT_FF`, and then calls `gaff_init()`. When userspace plays a rumble effect, the input force-feedback core calls `hid_gaff_play()`, which fills report bytes for right and left motors, sends the report, then sends a second magic sequence. If `CONFIG_GREENASIA_FF` is disabled, `gaff_init()` is a no-op and the driver still binds as a regular HID driver.

## Dependencies
The file depends on HID core parsing/startup, Linux input force-feedback support, slab allocation helpers, and `hid-ids.h` for `USB_VENDOR_ID_GREENASIA`.

## Integration points
It registers as the `greenasia` HID driver through `module_hid_driver()`. The only ID-table match is `HID_USB_DEVICE(USB_VENDOR_ID_GREENASIA, 0x0012)`. Its integration with userspace is through the input device's `FF_RUMBLE` capability.

## Risks
The output report format is assumed from the first output report and first field; descriptor variations can fail initialization or send the wrong bytes. `ga_probe()` ignores the return value of `gaff_init()`, so a probe may succeed without force feedback. Allocated `gaff_device` memory is owned by the memless FF core only if creation succeeds; failures are freed locally.

## Test/build signals
Build depends on the driver and optional `CONFIG_GREENASIA_FF`. Probe logs and presence of `FF_RUMBLE` on the input node indicate success. Runtime validation needs a matching controller and force-feedback playback, with failure coverage for missing inputs, missing output reports, short report fields, and configurations where `CONFIG_GREENASIA_FF` is off.
