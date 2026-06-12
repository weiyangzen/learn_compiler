# Research: sources/linux/drivers/platform/x86/toshiba-wmi.c

## Purpose

`toshiba-wmi.c` is a Toshiba WMI hotkey driver skeleton for WMI event GUID `59142400-C6A3-40FA-BADB-8A2652834100`. It detects Toshiba systems with that WMI GUID, allocates an input device, installs a WMI notify handler, and logs currently unknown event payloads.

## Important APIs/Data Structures

- `WMI_EVENT_GUID` defines the WMI event source and is also exported through `MODULE_ALIAS("wmi:" WMI_EVENT_GUID)`.
- `toshiba_wmi_input_dev` is the single global input device.
- `toshiba_wmi_keymap` is currently empty except for `KE_END`; it documents that key values are still unknown.
- `toshiba_wmi_notify` receives WMI ACPI objects and logs the object type when an event arrives.
- `toshiba_wmi_dmi_table` limits loading to systems whose DMI system vendor is `TOSHIBA`.

## Control Flow

At module init, `toshiba_wmi_init` checks both `wmi_has_guid(WMI_EVENT_GUID)` and the Toshiba DMI table. If either check fails, it returns `-ENODEV`. `toshiba_wmi_input_setup` then allocates the input device, assigns name and physical path, initializes sparse-keymap support, installs the WMI notify handler, and registers the input device.

On unload, `toshiba_wmi_exit` removes the notify handler and unregisters the input device if the WMI GUID is present. Notifications themselves do not report input events yet; they only ignore null objects and print debug information for unknown data.

## Dependencies

The file depends on WMI helpers, ACPI object types, DMI system matching, the input core, and sparse-keymap helpers.

## Integration Points

- WMI matching is by GUID alias and explicit `wmi_has_guid` check.
- DMI matching prevents non-Toshiba systems with the same GUID from using the driver.
- Input integration creates `Toshiba WMI hotkeys`, but no meaningful key events are currently generated.
- The driver interacts indirectly with `toshiba_acpi.c`: that ACPI driver avoids monitoring hotkeys when the same WMI GUID is present.

## Risks

- The keymap is intentionally empty, so the driver registers an input device without decoding or reporting useful hotkeys.
- The notify handler performs minimal validation and no object parsing; future decoding must add type and bounds checks.
- Global state means only one WMI input device is supported.
- `toshiba_wmi_exit` gates destruction on `wmi_has_guid`, so cleanup assumptions depend on GUID visibility remaining consistent from init to exit.

## Test/Build Signals

Build coverage requires WMI, ACPI, DMI, input, and sparse-keymap support. Runtime signals include the WMI GUID being present, DMI vendor `TOSHIBA`, successful registration of `Toshiba WMI hotkeys`, WMI notify handler installation/removal, and debug messages showing unknown WMI event object types.
