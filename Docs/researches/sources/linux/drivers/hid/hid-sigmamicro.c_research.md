# Research: sources/linux/drivers/hid/hid-sigmamicro.c

## Purpose

`hid-sigmamicro.c` fixes a known SiGma Micro keyboard descriptor. The device descriptor describes the modifier-byte input for report ID 4 as an array, but it should be a variable bitmask.

## Important APIs/Data Structures

- `sm_0059_rdesc[]` is the exact known descriptor image used as a match template.
- `sm_report_fixup()` compares the device descriptor with `sm_0059_rdesc` and patches byte 99 from array semantics to variable semantics.
- `sm_devices[]` binds to `USB_DEVICE_ID_SIGMA_MICRO_KEYBOARD2`.
- `sm_driver` registers a report fixup callback only.

## Control Flow

During report descriptor fixup, the driver checks that the descriptor size exactly equals the template size and that all bytes match the stored template. On a match, it logs the fix and changes the input item at offset 99 to `0x02`. It then returns the descriptor to HID core for normal parsing and input handling.

## Dependencies

The file depends on HID core, module infrastructure, and USB/vendor IDs from `hid-ids.h`.

## Integration Points

The driver operates entirely as a descriptor repair layer ahead of generic HID keyboard handling. It does not add custom probe, raw-event, or input mapping behavior.

## Risks

The template match is strict; any harmless firmware descriptor variation will skip the fix. The upside is that accidental patching is unlikely. The driver assumes the target descriptor is mutable because it edits `rdesc` in place.

## Test/Build Signals

Build signals include successful registration of the `sigmamicro` HID driver. Runtime signals include the fixup log for the known keyboard, normal parsing of report IDs 1 through 6, and report ID 4 modifier/key bitmask behavior without stuck or missing modifier keys.
