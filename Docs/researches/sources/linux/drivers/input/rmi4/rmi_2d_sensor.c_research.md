# Research: sources/linux/drivers/input/rmi4/rmi_2d_sensor.c

## Purpose

This file provides shared helper logic for RMI4 2D sensors. It processes absolute objects, reports multitouch and relative events, configures input capabilities, and parses device-tree/platform properties for axis alignment and sensor behavior.

## Important APIs/Data Structures

- Exported helpers include `rmi_2d_sensor_abs_process()`, `rmi_2d_sensor_abs_report()`, `rmi_2d_sensor_rel_report()`, `rmi_2d_sensor_configure_input()`, and `rmi_2d_sensor_of_probe()`.
- `struct rmi_2d_sensor` from the header stores the input device, axis ranges, x/y/mm data, report mode, topbuttonpad flag, and `struct rmi_2d_axis_alignment`.
- `struct rmi_2d_sensor_abs_object` stores per-contact type, tracking ID, coordinates, pressure, width, and height.
- Internal helper `rmi_2d_sensor_set_input_params()` applies ABS/MT/key/prop capabilities to the input device.

## Control Flow

- Function drivers pass decoded contact objects to `rmi_2d_sensor_abs_process()`, which applies axis swapping, flips, clipping offsets, and clipping ranges to coordinates.
- `rmi_2d_sensor_abs_report()` iterates contact objects, reports MT slots when kernel tracking is enabled, reports contact pressure/width, updates BTN_TOUCH and finger count, and syncs pointer emulation.
- `rmi_2d_sensor_rel_report()` reports relative X/Y deltas when a function emits relative motion.
- `rmi_2d_sensor_configure_input()` creates or reuses an input device, configures capabilities from sensor metadata, names/parents it through the RMI function, and registers it.
- `rmi_2d_sensor_of_probe()` reads firmware/platform properties such as axis inversion, swapping, clipping, offset, tracking policy, topbuttonpad, and sensor type.

## Dependencies

- Depends on Linux input and input-mt helpers, device-tree property APIs, RMI bus/function objects, and platform data from `<linux/rmi.h>`.
- Uses `rmi_dbg()` for RMI-specific debug logging.
- Requires function drivers such as F11/F12 to populate sensor limits and decoded object arrays before calling the helpers.

## Integration Points

- Shared by RMI function drivers that implement 2D touch sensors.
- Produces the Linux input device that userspace sees for an RMI touchpad/touchscreen.
- Consumes RMI platform data supplied by transports, including Synaptics InterTouch created from the PS/2 Synaptics driver.

## Risks

- Axis transforms must be applied consistently before reporting; wrong order changes coordinate orientation or clipping.
- Kernel tracking versus device tracking changes slot semantics and can affect userspace gesture stacks.
- Device-tree/platform overrides can produce invalid min/max ranges if not validated by callers.
- Shared helper changes affect multiple RMI function drivers, not just one sensor type.

## Test/Build Signals

- Build signal: exported helper symbols link into selected F11/F12-like function drivers when `CONFIG_RMI4_2D_SENSOR` is enabled.
- Runtime signal: registered input devices expose correct ABS_MT ranges, BTN_TOUCH, INPUT_PROP_DIRECT/POINTER, and optional topbuttonpad properties.
- Event signal: transformed contacts produce stable MT slots and relative deltas appear through REL_X/REL_Y when reported.
