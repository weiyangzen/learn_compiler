# Research: sources/linux/drivers/hid/bpf/progs/Huion__Inspiroy-2-M.bpf.c

## Purpose
This HID-BPF program fixes Huion Inspiroy 2 M descriptors and input events so both default firmware-mode and raw tablet-mode reports expose coherent pen, pad, button, and wheel devices.

## Important APIs/Data Structures
- `HID_BPF_CONFIG()` matches USB Huion VID `0x256C`, PID `0x0067`.
- `UDEV_PROP_HUION_FIRMWARE_ID` and `EXPECTED_FIRMWARE_ID` select duplicate-node suppression.
- `fixed_rdesc_pad`, `fixed_rdesc_pen`, and `fixed_rdesc_vendor` define replacement descriptors.
- `disabled_rdesc_pen` and `disabled_rdesc_pad` hide inactive firmware-mode nodes when the firmware ID confirms raw-mode tooling.
- `hid_fix_rdesc()` performs descriptor replacement.
- `inspiroy_2_fix_events()` maps keyboard-style pad reports and raw vendor reports into tablet pad reports.

## Control Flow
Probe accepts only pad, pen, or vendor descriptor lengths. Descriptor fixup replaces matching descriptors, disabling default pad/pen nodes when the expected firmware ID is present. Event fixup handles default-mode report ID 3 by translating known key combinations into button or wheel values. Raw-mode vendor report ID 8 is rewritten into a packed pad report when the vendor packet indicates pad data; pen packets are left unchanged.

## Dependencies
It depends on HID-BPF helpers, descriptor-building macros, udev-provided firmware metadata, and exact Huion report formats.

## Integration Points
The program attaches descriptor and device-event callbacks through HID-BPF. It complements userspace mode-switching by making either firmware mode or raw mode usable through normal HID input devices.

## Risks
The mappings are specific to known firmware report bytes. New firmware can alter key combinations, descriptor lengths, or raw packet flags. `last_button_state` preserves raw-mode state and must stay consistent when wheel-only reports arrive.

## Test/Build Signals
Signals include successful BPF verification, probe acceptance for the three descriptor lengths, correct udev firmware-ID behavior, expected pad buttons/wheel events, and unmodified valid pen input.
