# Research: sources/linux/drivers/regulator/wm8400-regulator.c

## Purpose
This file implements regulator support for the WM8400 PMIC. It exposes four LDOs and two DCDC regulators through descriptor tables and provides an exported helper for the parent MFD platform setup to instantiate regulator platform devices.

## Important APIs and Data Structures
- `wm8400_ldo_ranges` defines the shared LDO voltage ranges.
- `wm8400_ldo_ops` uses regmap-backed enable and voltage selector helpers.
- `wm8400_dcdc_ops` adds DCDC mode get/set and optimum-mode callbacks to regmap-backed voltage operations.
- `regulators[]` is the static descriptor table for LDO1-4 and DCDC1-2.
- `wm8400_register_regulator()` exports platform-device creation for a selected regulator ID.

## Control Flow
The DCDC mode getter bulk-reads two control registers and interprets sleep, active, and force-PWM bits as standby, idle, fast, or normal mode. The mode setter updates force-PWM and active/sleep bits for fast, normal, or idle modes.

Probe derives the parent `struct wm8400` from the embedded platform device array, fills regulator config with platform init data and the parent regmap, registers the descriptor indexed by `pdev->id`, and stores the regulator device.

`wm8400_register_regulator()` checks for duplicate registration, fills the embedded platform device name, ID, parent, and platform data, then registers it.

## Dependencies
- WM8400 MFD private header and parent regmap.
- Platform init data supplied by the parent MFD setup.
- Regulator framework regmap helpers.
- Platform driver registration at subsystem init.

## Integration Points
- Platform driver name and alias are `wm8400-regulator`.
- The parent MFD calls `wm8400_register_regulator()` to enable software control for individual rails.
- DCDC mode bits are translated into standard regulator modes for consumers.
- LDO and DCDC descriptors share the same probe path through `pdev->id`.

## Risks
- `wm8400_register_regulator()` mutates embedded platform-device fields directly and depends on parent lifetime.
- DCDC mode setter does not support `REGULATOR_MODE_STANDBY`, even though the getter can report standby when sleep is set.
- DCDC optimum mode always returns normal, so dynamic efficiency selection is minimal.
- Invalid `pdev->id` would index outside `regulators[]`; correctness depends on parent registration.

## Test and Build Signals
- Build requires WM8400 MFD support and regulator framework.
- Registration tests should verify duplicate registration returns `-EBUSY` and valid IDs create devices.
- Runtime tests should validate LDO voltage selection and DCDC fast/normal/idle mode transitions.
- Suspend or hardware-default tests should cover getter behavior when DCDC sleep bits are already set.
