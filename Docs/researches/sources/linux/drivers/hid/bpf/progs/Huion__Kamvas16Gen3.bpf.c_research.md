# Research: sources/linux/drivers/hid/bpf/progs/Huion__Kamvas16Gen3.bpf.c

## Purpose

This HID-BPF program fixes the Huion Kamvas 16 Gen 3. It replaces the vendor descriptor with a descriptor Linux can interpret, disables inactive tablet/wheel nodes when switched firmware is detected, corrects raw pen byte ordering and tilt sign, and translates vendor button/wheel reports into a synthetic tablet pad report.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds USB Huion PID `0x2009`.
- Descriptor constants identify vendor, tablet, and wheel descriptors with lengths `36`, `328`, and `200`.
- Vendor report constants define report ID `8`, report length `14`, and subtype values for pen, pen-out, buttons, and wheels.
- `fixed_rdesc_vendor` is the replacement descriptor for raw vendor mode; `disabled_rdesc_tablet` and `disabled_rdesc_wheel` are minimal vendor descriptors used to silence duplicate nodes.
- `UDEV_PROP_HUION_FIRMWARE_ID` and `EXPECTED_FIRMWARE_ID` select whether tablet/wheel nodes are disabled.
- `last_button_state` preserves the current button state across separate wheel reports.

## Control Flow

- `hid_fix_rdesc_huion_kamvas16_gen3()` checks the descriptor size and firmware ID before copying disabled descriptors for inactive tablet/wheel nodes.
- The vendor descriptor is always replaced so manual mode switching still yields a useful HID layout.
- `hid_fix_event_huion_kamvas16_gen3()` processes only full vendor reports with report ID `8`.
- For pen reports, it negates Y tilt and rearranges bytes so the raw report matches the fixed descriptor's expected axis/pressure layout.
- For button and wheel reports, it overlays a packed pad report onto the input buffer, converts wheel direction to signed deltas, and filters new button presses while a button is already held.
- `probe()` restricts the attachment to the three known descriptor lengths.

## Dependencies

- HID-BPF helper APIs provide mutable report descriptor and event access.
- The byte shuffle depends on the Kamvas 16 Gen 3 vendor pen report's exact raw layout.
- HID descriptor helper macros from local headers define the replacement descriptor.
- Udev firmware metadata is used for duplicate node suppression but not required for vendor descriptor replacement.

## Integration Points

- Registers both event and report-descriptor hooks with `HID_BPF_OPS(huion_kamvas16_gen3)`.
- Bridges Huion vendor-mode reports into the standard Linux input model for pen axes, pressure, tilt, buttons, and two wheels.
- Coordinates with userspace switch tools by keeping raw vendor mode usable even when the udev firmware property is absent.
- The synthetic pad report ID `9` is consumed by the fixed descriptor's tablet-pad collection.

## Risks

- Any firmware change to raw report ordering can break the byte rearrangement silently.
- The single-button filtering prevents some multi-button combinations by design.
- Descriptor-size matching can make the program fail closed on new firmware.
- The mutable overlay writes a smaller synthetic report into a larger vendor buffer; future descriptor changes must keep sizes consistent.

## Test/Build Signals

- Build signal: BPF compilation of the large descriptor arrays and bitfield struct overlays must pass with `-Werror`.
- Probe signal: descriptor sizes `36`, `328`, and `200` should bind.
- Runtime signal: pen coordinates/pressure should decode correctly after byte reordering, and Y tilt should be inverted relative to raw input.
- Regression signal: wheel reports should not erase held button state and button reports should release cleanly.
