# Research: sources/linux/include/linux/platform_data/usb-ohci-s3c2410.h

## Purpose
Defines S3C2410 OHCI platform data, primarily port power-control hooks and board wiring details.

## Important APIs and Data Structures
- Data structures: `struct s3c2410_hcd_port`, `struct s3c2410_hcd_info`.
- Macros/constants: `S3C_HCDFLG_USED`. These are primarily constant/helper macro values used by callers and consumers.
- Functions/prototypes: `s3c_ohci_set_platdata()`, `s3c2410_usb_report_oc()`.
- Callback hooks carried in data structures include `power_control()`, `enable_oc()`, `report_oc()`.
- `struct s3c2410_hcd_port` notable fields include `flags`, `power`, `oc_status`, `oc_changed`; these are the fields most likely to define the driver contract.
- `struct s3c2410_hcd_info` notable fields include `hcd`, `port`, `power_control() callback`, `enable_oc() callback`, `report_oc() callback`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.
Conditional inline stubs are part of the build-time control flow: callers can compile when a feature is disabled, while enabled builds bind to the real implementation.

## Dependencies
The header has no direct include dependencies in the file; it relies on includers or forward declarations for any referenced types.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/usb-ohci-s3c2410.h` is included by legacy board files, platform-device setup code, or the matching USB driver so both sides agree on the platform data layout.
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
