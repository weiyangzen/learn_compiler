# Research: sources/linux/drivers/input/rmi4/rmi_2d_sensor.h

## Purpose

This header defines the shared data model and helper prototypes used by RMI4 2D sensor function drivers.

## Important APIs/Data Structures

- `enum rmi_2d_sensor_object_type` classifies reported objects as none, finger, stylus, palm, unclassified, or gloved finger.
- `struct rmi_2d_sensor_abs_object` describes one decoded contact with object type, tracking ID, X/Y, Z, width, and height.
- `struct rmi_2d_sensor` stores sensor geometry, input device pointer, report parameters, tracking behavior, axis alignment, and topbuttonpad/sensor type settings.
- Prototypes expose device-tree probing, absolute-object processing/reporting, relative reporting, and input configuration helpers.

## Control Flow

- The header has no executable control flow.
- Function drivers fill `struct rmi_2d_sensor`, call `rmi_2d_sensor_of_probe()` for overrides, configure input through `rmi_2d_sensor_configure_input()`, then pass decoded objects to processing/reporting helpers.

## Dependencies

- Includes `<linux/rmi.h>` for RMI platform data and axis alignment definitions.
- References `struct rmi_function`, `struct input_dev`, and `struct device` through included kernel headers and RMI declarations.
- Implementations live in `rmi_2d_sensor.c`.

## Integration Points

- Used by RMI4 function handlers that decode 2D sensor data, especially F11/F12-style drivers selected by Kconfig.
- Forms the contract between transport/platform properties and input device registration/reporting.
- `axis_align` embeds platform policy supplied by device tree, board data, or Synaptics InterTouch setup.

## Risks

- Struct field semantics are shared across multiple function drivers; changing them can break all 2D reporting.
- Object type mapping affects MT tool state and userspace palm/stylus interpretation.
- Sensor max/resolution fields must be populated before input configuration, or userspace sees wrong ABS ranges.

## Test/Build Signals

- Build signal: function drivers compile against the helper prototypes and struct definitions.
- Runtime signal: sensors configured through this contract register input devices with the expected axes and contact reporting.
- Regression signal: mismatched object array length or tracking IDs shows up as broken multitouch slot behavior.
