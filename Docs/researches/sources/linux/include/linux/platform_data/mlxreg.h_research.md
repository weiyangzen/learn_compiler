# Research: sources/linux/include/linux/platform_data/mlxreg.h

## Purpose
Defines common Mellanox register platform data structures used by LEDs, hotplug, IO, and other mlxreg platform drivers.

## Important APIs and Data Structures
- Data structures: `struct mlxreg_core_hotplug_notifier`, `struct mlxreg_hotplug_device`, `struct mlxreg_core_data`, `struct mlxreg_core_item`, `struct mlxreg_core_platform_data`, `struct mlxreg_core_hotplug_platform_data`.
- Enums: `enum mlxreg_wdt_type`, `enum mlxreg_hotplug_kind`, `enum mlxreg_hotplug_device_action`.
- Macros/constants: `MLXREG_CORE_LABEL_MAX_SIZE`, `MLXREG_CORE_WD_FEATURE_NOWAYOUT`, `MLXREG_CORE_WD_FEATURE_START_AT_BOOT`. These are primarily limit/size constant, register/resource constant values used by callers and consumers.
- Callback hooks carried in data structures include `user_handler()`, `completion_notify()`.
- `struct mlxreg_core_hotplug_notifier` notable fields include `identity`, `handle`, `user_handler() callback`; these are the fields most likely to define the driver contract.
- `struct mlxreg_hotplug_device` notable fields include `adapter`, `client`, `brdinfo`, `nr`, `pdev`, `action`, `handle`, `user_handler() callback`; these are the fields most likely to define the driver contract.
- `struct mlxreg_core_data` notable fields include `label`, `reg`, `mask`, `bit`, `capability`, `reg_prsnt`, `reg_sync`, `reg_pwr`; these are the fields most likely to define the driver contract.
- `struct mlxreg_core_item` notable fields include `data`, `kind`, `aggr_mask`, `reg`, `mask`, `capability`, `cache`, `count`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code.

## Dependencies
The header has no direct include dependencies in the file; it relies on includers or forward declarations for any referenced types.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/mlxreg.h` is included by legacy board files, platform-device setup code, or the matching platform integration driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Callback hooks must obey the driver context that invokes them; sleeping, locking, or lifetime assumptions can be wrong if board code treats them as generic utility calls.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
