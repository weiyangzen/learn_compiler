# Research: sources/linux/include/linux/platform_data/mmc-omap.h

## Purpose
Defines OMAP MMC controller platform data and per-slot state, providing card detect/write protect hooks, voltage capabilities, and power callbacks.

## Important APIs and Data Structures
- Data structures: `struct omap_mmc_platform_data`, `struct omap_mmc_slot_data`.
- Macros/constants: `OMAP_MMC_MAX_SLOTS`, `MMC_OMAP7XX`, `MMC_OMAP15XX`, `MMC_OMAP16XX`. These are primarily constant/helper macro, limit/size constant values used by callers and consumers.
- Functions/prototypes: `omap_mmc_notify_cover_event()`.
- Callback hooks carried in data structures include `init()`, `cleanup()`, `shutdown()`, `get_context_loss_count()`, `set_bus_mode()`, `set_power()`, `get_ro()`, `remux()`, `before_set_reg()`, `after_set_reg()`, `init_card()`, `get_cover_state()`, `card_detect()`.
- `struct omap_mmc_platform_data` notable fields include `dev`, `max_freq`, `init() callback`, `cleanup() callback`, `shutdown() callback`, `get_context_loss_count() callback`, `controller_flags`, `reg_offset`; these are the fields most likely to define the driver contract.
- `struct omap_mmc_slot_data` notable fields include `wires`, `caps`, `pm_caps`, `features`, `switch_pin`, `gpio_wp`, `set_bus_mode() callback`, `power_on`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.

## Dependencies
The header has no direct include dependencies in the file; it relies on includers or forward declarations for any referenced types.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/mmc-omap.h` is included by legacy board files, platform-device setup code, or the matching MMC/SD driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- Because this is under `include/linux/platform_data/`, it mainly supports non-Device-Tree or compatibility paths; newer systems may describe the same hardware through firmware nodes, ACPI, or Device Tree bindings.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Callback hooks must obey the driver context that invokes them; sleeping, locking, or lifetime assumptions can be wrong if board code treats them as generic utility calls.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
