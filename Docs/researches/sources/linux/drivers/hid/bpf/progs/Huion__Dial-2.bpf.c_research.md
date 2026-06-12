# Research: sources/linux/drivers/hid/bpf/progs/Huion__Dial-2.bpf.c

## Purpose
This HID-BPF program fixes Huion Dial 2 tablet descriptors and events so firmware-mode and raw tablet-mode reports expose usable pen, pad, buttons, and dual-dial input.

## Important APIs/Data Structures
- `HID_BPF_CONFIG()` matches USB Huion VID `0x256C`, PID `0x0060`.
- `UDEV_PROP_HUION_FIRMWARE_ID` and `EXPECTED_FIRMWARE_ID` control whether duplicate firmware-mode nodes are disabled.
- Fixed descriptors include `fixed_rdesc_pad`, `fixed_rdesc_pen`, and `fixed_rdesc_vendor`.
- Disabled descriptors include `disabled_rdesc_pen` and `disabled_rdesc_pad`.
- `dial_2_fix_rdesc()` rewrites descriptors; `dial_2_fix_events()` rewrites input reports.
- `last_button_state` preserves raw-mode pad button state across dial reports.

## Control Flow
Descriptor fixup selects behavior by original descriptor length. If a matching firmware ID is present, default pad/pen descriptors are replaced with disabled vendor descriptors; otherwise pad and pen are replaced with fixed descriptors. Vendor descriptors are always fixed. Event fixup maps default-mode keyboard/dial reports into pad reports, and raw-mode vendor reports into packed pad reports while leaving pen reports alone.

## Dependencies
It depends on HID-BPF helpers, report-descriptor construction macros, udev-provided firmware ID properties, and exact Huion report IDs and lengths.

## Integration Points
The program uses HID-BPF descriptor and device-event hooks. Userspace tools such as Huion mode switchers can influence duplicate-node handling by setting the firmware ID property.

## Risks
The program encodes many hard-coded report IDs, lengths, and key-combination mappings. Incorrect firmware-ID handling can either create duplicate devices or disable active nodes. Event rewriting assumes report buffers are large enough for fixed outputs.

## Test/Build Signals
Signals include BPF load and probe acceptance for the three descriptor sizes, correct descriptor replacement in firmware and raw modes, pad button/dial events appearing as expected, and pen reports remaining valid.
