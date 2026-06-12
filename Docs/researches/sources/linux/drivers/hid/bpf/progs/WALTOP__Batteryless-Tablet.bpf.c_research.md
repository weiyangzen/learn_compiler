# Research: sources/linux/drivers/hid/bpf/progs/WALTOP__Batteryless-Tablet.bpf.c

## Purpose

This HID-BPF program fixes a WALTOP batteryless tablet by replacing its report descriptor, correcting an ambiguous secondary barrel button report, and reshaping pressure values into a more useful curve. It converts firmware quirks into normal pen input semantics.

## Important APIs/Data Structures

- `HID_BPF_CONFIG` binds USB WALTOP VID `0x172f`, PID `0x0505`.
- `EXPECTED_RDESC_SIZE` is `335`; `PEN_REPORT_ID` is `16`.
- Button masks `TIP_SWITCH`, `BARREL_SWITCH`, and `SECONDARY_BARREL_SWITCH` describe bits in `data[1]`.
- `fixed_rdesc` is the replacement descriptor copied wholesale during report descriptor fixup.
- `last_button_state` tracks prior button bits to identify the first ambiguous tip+barrel press.
- Helper functions `bitwidth32()`, `floor_log2_32()`, and `scaled_log2()` implement a fixed-point pressure curve.

## Control Flow

- `hid_fix_rdesc()` replaces the original descriptor with `fixed_rdesc` and returns the fixed descriptor size.
- `waltop_fix_events()` ignores reports whose ID is not `PEN_REPORT_ID`.
- When a report shows simultaneous tip and barrel down while neither was previously held, the hook clears both and sets secondary barrel instead.
- It then stores the current button state and rescales the 16-bit pressure value from bytes `6` and `7`.
- Pressure values up to `102` are multiplied by `12`; larger values are passed through the scaled log2 approximation.
- `probe()` accepts only the expected descriptor size.

## Dependencies

- HID-BPF descriptor and event helpers.
- BPF compiler support for `__builtin_clzg()` used in `bitwidth32()`.
- Stable pen report layout, especially button byte `1` and pressure bytes `6..7`.
- Linux HID digitizer semantics as expressed by the replacement descriptor.

## Integration Points

- Runs before HID parsing to expose the corrected descriptor.
- Runs in the event path to repair button semantics and pressure scaling before Linux input processing.
- Integrates a vendor-specific tablet into normal stylus button and pressure behavior.

## Risks

- Pressure remapping is heuristic; it improves the observed sensor curve but changes raw pressure values for all users.
- The secondary barrel correction only handles the unambiguous initial tip+barrel case and may not cover every firmware sequence.
- Descriptor replacement is all-or-nothing and tied to the exact `335` byte original descriptor.
- `__builtin_clzg()` support depends on the compiler version used by the Makefile.

## Test/Build Signals

- Build signal: clang must support the used builtin and compile the fixed-point math under BPF restrictions.
- Probe signal: only descriptor size `335` should attach.
- Runtime signal: secondary barrel button presses should not appear as false tip+barrel contacts, and pressure should ramp smoothly.
- Regression signal: normal tip and barrel use should remain unchanged outside the ambiguous first-press case.
