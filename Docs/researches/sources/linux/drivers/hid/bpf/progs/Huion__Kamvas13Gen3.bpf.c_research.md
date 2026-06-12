# Research: sources/linux/drivers/hid/bpf/progs/Huion__Kamvas13Gen3.bpf.c

## Purpose

This HID-BPF program supports the Huion Kamvas 13 Gen 3 by replacing the raw/vendor descriptor with a Linux-friendly pen and pad descriptor, disabling unused tablet/wheel interfaces when firmware-mode metadata says the device is switched, and rewriting raw vendor events into normal stylus, button, and wheel reports.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds USB Huion PID `0x2008`.
- Descriptor constants identify the vendor, tablet, and wheel interfaces: `36`, `368`, and `108` bytes respectively.
- Vendor report constants define report ID `8`, length `14`, and subtypes for pen, pen-out, buttons, and wheels.
- `CUSTOM_PAD_REPORT_ID` defines the synthetic pad report ID exposed by `fixed_rdesc_vendor`.
- `UDEV_PROP_HUION_FIRMWARE_ID`, `EXPECTED_FIRMWARE_ID`, `disabled_rdesc_tablet`, and `disabled_rdesc_wheel` control duplicate interface suppression.
- `last_button_state` keeps the last accepted pad-button state while wheel reports arrive separately.

## Control Flow

- `hid_fix_rdesc_huion_kamvas13_gen3()` optionally disables tablet and wheel descriptors when the firmware ID prefix matches `HUION_M22c_`.
- The vendor descriptor is always replaced with `fixed_rdesc_vendor` so manually switched devices still expose a working descriptor even without udev metadata.
- `hid_fix_event_huion_kamvas13_gen3()` only processes full-length vendor reports with report ID `8`.
- Pen and pen-out subtypes pass through with Y tilt inverted in `data[11]`.
- Button and wheel subtypes are recast in place to a packed synthetic pad report, with wheel direction bytes converted from device values to signed `1` or `-1`.
- Button-state filtering ignores new nonzero button values while another button is held, reducing false press/release sequences from multi-button combinations.

## Dependencies

- Uses HID-BPF helper headers and HID report descriptor helper macros to construct the large replacement descriptors.
- Depends on fixed raw vendor byte layout for subtype extraction from the high nibble of `data[1]`.
- Depends on udev-supplied firmware ID when duplicate tablet/wheel nodes should be disabled.
- Uses packed local structs to overlay the mutable event buffer.

## Integration Points

- Registers descriptor and event hooks in `HID_BPF_OPS(huion_kamvas13_gen3)`.
- Integrates raw Huion vendor reports into Linux input as stylus axes, pressure, tilt, pad buttons, and two wheels.
- Keeps inactive firmware-mode interfaces from creating duplicate devices after the tablet is switched to vendor mode.
- `probe()` accepts only the three descriptor sizes used by this device's exposed interfaces.

## Risks

- The fixed descriptor is very large and tightly coupled to the firmware's raw report shape.
- Button filtering is intentionally heuristic and may drop legitimate simultaneous button combinations.
- Descriptor-length changes from firmware updates will prevent probe attachment until constants are updated.
- Global `last_button_state` can preserve stale button state if a release report is lost or malformed.

## Test/Build Signals

- Build signal: successful BPF object generation validates the large static descriptor and packed event overlay.
- Probe signal: sizes `36`, `368`, and `108` should be accepted; other descriptor sizes should return `-EINVAL`.
- Runtime signal: raw pen reports should show corrected Y tilt, and pad reports should expose stable buttons plus top/bottom wheel deltas.
- Regression signal: when `HUION_FIRMWARE_ID` starts with `HUION_M22c_`, only the vendor-mode device should remain active.
