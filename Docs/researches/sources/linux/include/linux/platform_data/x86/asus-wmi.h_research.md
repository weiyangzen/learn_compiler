# Research: sources/linux/include/linux/platform_data/x86/asus-wmi.h

## Purpose
Defines ASUS WMI platform data and constants shared by ASUS laptop platform drivers.

## Important APIs and Data Structures
- Data structures: `struct asus_hid_listener`.
- Enums: `enum asus_ally_mcu_hack`, `enum asus_hid_event`.
- Macros/constants: `ASUS_WMI_MGMT_GUID`, `ASUS_ACPI_UID_ASUSWMI`, `ASUS_WMI_METHODID_SPEC`, `ASUS_WMI_METHODID_SFBD`, `ASUS_WMI_METHODID_GLCD`, `ASUS_WMI_METHODID_GPID`, `ASUS_WMI_METHODID_QMOD`, `ASUS_WMI_METHODID_SPLV`, `ASUS_WMI_METHODID_AGFN`, `ASUS_WMI_METHODID_SFUN`, `ASUS_WMI_METHODID_SDSP`, `ASUS_WMI_METHODID_GDSP`, `ASUS_WMI_METHODID_DEVP`, `ASUS_WMI_METHODID_OSVR`. These are primarily constant/helper macro values used by callers and consumers.
- Functions/prototypes: `set_ally_mcu_hack()`, `set_ally_mcu_powersave()`, `asus_wmi_get_devstate_dsts()`, `asus_wmi_set_devstate()`, `asus_wmi_evaluate_method()`, `asus_hid_register_listener()`, `asus_hid_unregister_listener()`, `asus_hid_event()`.
- Callback hooks carried in data structures include `brightness_set()`.
- `struct asus_hid_listener` notable fields include `list`, `brightness_set() callback`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.
Conditional inline stubs are part of the build-time control flow: callers can compile when a feature is disabled, while enabled builds bind to the real implementation.

## Dependencies
The header directly includes `<linux/errno.h>`, `<linux/types.h>`, so users inherit those type definitions and helper macros.
Kconfig symbols referenced in this file: `CONFIG_ASUS_WMI`.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/x86/asus-wmi.h` is included by legacy board files, platform-device setup code, or the matching x86 platform driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Callback hooks must obey the driver context that invokes them; sleeping, locking, or lifetime assumptions can be wrong if board code treats them as generic utility calls.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.
- Inline disabled-feature stubs must preserve caller expectations for return values and side effects, or disabled Kconfig builds will behave differently from enabled builds.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
