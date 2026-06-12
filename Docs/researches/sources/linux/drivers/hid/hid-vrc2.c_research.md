# Research: sources/linux/drivers/hid/hid-vrc2.c

## Purpose
Provides a corrected HID descriptor and probe filter for the VRC-2 two-axis car controller.

## Important APIs/Data Structures
- Local VID/PID macros `USB_VENDOR_ID_VRC2` and `USB_DEVICE_ID_VRC2`.
- `vrc2_rdesc_fixed[]`: replacement joystick descriptor with two 16-bit absolute axes and three constant bytes.
- `vrc2_report_fixup()`: always supplies the fixed descriptor for accepted interfaces.
- `vrc2_probe()`: ignores a bogus endpoint/interface with descriptor size 23, then parses and starts HID.

## Control Flow
On probe, the driver rejects devices whose `dev_rsize` is 23 because that interface is documented as bogus. Other matched interfaces are parsed; during parse, report fixup replaces the descriptor with `vrc2_rdesc_fixed`; then HID hardware starts with default connections.

## Dependencies
- HID report fixup and probe callbacks.
- Linux device/module infrastructure.
- Locally defined VID/PID because the IDs are considered borrowed and are not added to `hid-ids.h`.

## Integration Points
- Binds directly to the local USB ID table.
- Converts a noncompliant/bad descriptor into a standard joystick-style input interface.

## Risks
- The bogus-interface filter is based solely on descriptor size 23; firmware changes could require a different discriminator.
- Always replacing the descriptor for non-bogus interfaces assumes there is only one useful VRC-2 report layout.
- Local VID/PID definitions avoid global ID pollution but can obscure cross-driver conflicts.

## Test/Build Signals
- Build validates HID callback signatures and local ID table registration.
- Runtime validation is the log message for descriptor fixup and correct two-axis joystick input on hardware.
