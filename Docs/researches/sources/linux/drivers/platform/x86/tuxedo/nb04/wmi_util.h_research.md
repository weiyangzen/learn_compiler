# Research: sources/linux/drivers/platform/x86/tuxedo/nb04/wmi_util.h

## Purpose
Defines the NB04 WMI method ABI used by the TUXEDO LampArray driver, including method IDs, fixed buffer sizes, device-status constants, keyboard layout constants, and RGB update payload layouts.

## Important APIs/Data Structures
Important definitions include `TUX_GET_DEVICE_STATUS_*` constants, `TUX_KBL_SET_MULTIPLE_KEYS_LIGHTING_SETTINGS_COUNT_MAX`, `union tux_wmi_xx_8in_80out_in_t`, `union tux_wmi_xx_8in_80out_out_t`, `union tux_wmi_xx_496in_80out_in_t`, and `union tux_wmi_xx_496in_80out_out_t`. Method enums assign `TUX_GET_DEVICE_STATUS = 2` and `TUX_KBL_SET_MULTIPLE_KEYS = 6`. The header declares the two public helper functions implemented in `wmi_util.c`.

## Control Flow
The header itself has no runtime flow. It constrains callers to fill typed packed views over raw byte arrays before calling the WMI wrappers.

## Dependencies
Includes `linux/wmi.h` for `struct wmi_device` and uses Linux bit macros and packed struct layout conventions through included kernel headers.

## Integration Points
Shared by `wmi_ab.c` and `wmi_util.c`. It is the contract between HID LampArray report translation and vendor WMI method invocation.

## Risks
Packed union layout must match firmware exactly. Changing array sizes, field order, or method IDs can break hardware control. The spelling `ANSII` is part of local constant naming and should be treated carefully to avoid mismatches.

## Test/Build Signals
Build errors in `wmi_ab.c` or `wmi_util.c` catch many signature changes. Runtime validation depends on successful keyboard status queries and accepted RGB update calls.
