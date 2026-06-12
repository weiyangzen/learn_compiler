# Research: sources/linux/drivers/platform/x86/lenovo/wmi-helpers.h

## Purpose
This header defines shared Lenovo WMI helper types, method argument layout, thermal-mode IDs, and exported helper prototypes.

## Important APIs/Data Structures
`struct wmi_method_args_32` is the two-u32 argument format used by several Lenovo WMI methods. `enum lwmi_event_type` defines `LWMI_GZ_GET_THERMAL_MODE`. `enum thermal_mode` contains none, quiet, balanced, performance, extreme, and custom mode IDs.

## Control Flow
The header itself has no control flow. It defines the contract used by notifier callbacks and WMI method wrappers.

## Dependencies
It includes Linux integer types and forward declares `device`, `notifier_block`, and `wmi_device`.

## Integration Points
`wmi-helpers.c` implements the declarations. GameZone, Other Mode, capdata, and events drivers share the thermal-mode constants and helper prototypes.

## Risks
The enum values are firmware ABI values. Changing them would break WMI calls and capability-data IDs. `wmi_method_args_32` layout must remain the two-u32 format expected by firmware.

## Test/Build Signals
Build signals include successful compilation of all Lenovo WMI consumers. Runtime validation happens through GameZone profile setting, Other Mode attribute access, and capdata attribute ID formation.
