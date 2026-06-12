# Research: sources/linux/drivers/usb/core/usb.h

## Purpose
`usb.h` is an internal header for `drivers/usb/core/`. It collects declarations shared across USB core implementation files and provides small inline helpers for type checks, power calculation, root-hub detection, PM stubs, and ACPI stubs.

## Important APIs/Data Structures
- Declares internal sysfs, endpoint, interface, device authorization, quirk, descriptor, configuration, generic-driver, hub, major-number, devio, usbfs, ACPI, and notification functions.
- Exposes core objects such as `usb_bus_type`, `usbmisc_class`, `usb_device_type`, `usb_if_device_type`, `usb_ep_device_type`, `usb_port_device_type`, `usb_generic_driver`, and `usbcore_name`.
- Inline helpers include `usb_get_max_power`, `is_usb_device`, `is_usb_interface`, `is_usb_endpoint`, `is_usb_port`, and `is_root_hub`.
- `usb_port_location_t` is a firmware-specific `u32` cookie for port location metadata.

## Control Flow
The header has no standalone runtime flow. Its conditional sections select real PM/ACPI declarations when enabled and no-op or success-returning inline stubs when those kernel features are disabled. Type helpers compare `struct device_type` pointers set by USB core objects.

## Dependencies
It includes `<linux/pm.h>` and `<linux/acpi.h>` and depends on USB core public structures such as `struct usb_device`, `struct usb_interface`, `struct usb_host_endpoint`, `struct usb_host_config`, `struct usb_driver`, and `struct usb_device_driver`. Many declarations are implemented in sibling USB core files outside this report's source scope.

## Integration Points
Every USB core C file that needs cross-file internals can include this header. It is the contract between device configuration, hub management, authorization, PM, usbfs/devio, sysfs, endpoint device creation, ACPI registration, and notifier paths. `usb_get_max_power` integrates descriptor power units with device speed.

## Risks
Because this is an internal umbrella header, declaration drift between this file and implementation files can break link-time integration. The type-check helpers depend on pointer identity of `device_type` singletons. PM and ACPI stubs hide feature-disabled behavior by returning success, so callers must not assume work occurred when the corresponding config is off.

## Test/Build Signals
Compile success across USB core files is the main signal. Build permutations with `CONFIG_PM` and `CONFIG_ACPI` enabled/disabled exercise the real declarations versus inline stubs. Runtime signals are indirect: PM callbacks, ACPI registration, sysfs groups, usbfs/devio, and hub functions must link and behave consistently with these declarations.
