# Research: sources/linux/include/linux/platform_data/pm33xx.h

## Purpose
Defines AM33xx/PM33xx power-management platform data and callbacks used by low-level suspend/resume code.

## Important APIs and Data Structures
- Data structures: `struct am33xx_pm_sram_addr`, `struct am33xx_pm_platform_data`, `struct am33xx_pm_sram_data`, `struct am33xx_pm_ro_sram_data`.
- Macros/constants: `WFI_FLAG_FLUSH_CACHE`, `WFI_FLAG_SELF_REFRESH`, `WFI_FLAG_SAVE_EMIF`, `WFI_FLAG_WAKE_M3`, `WFI_FLAG_RTC_ONLY`. These are primarily flag/quirk values used by callers and consumers.
- Callback hooks carried in data structures include `do_wfi()`, `init()`, `idle()`, `deinit()`, `soc_suspend()`, `fn()`, `cpu_suspend()`, `begin_suspend()`, `finish_suspend()`, `get_sram_addrs()`, `save_context()`, `restore_context()`, `check_off_mode_enable()`.
- `struct am33xx_pm_sram_addr` notable fields include `do_wfi() callback`, `do_wfi_sz`, `resume_offset`, `emif_sram_table`, `ro_sram_data`, `resume_address`; these are the fields most likely to define the driver contract.
- `struct am33xx_pm_platform_data` notable fields include `init() callback`, `deinit() callback`, `cpu_suspend() callback`, `begin_suspend() callback`, `finish_suspend() callback`, `get_sram_addrs() callback`, `save_context() callback`, `restore_context() callback`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Callback fields defer board-specific behavior to machine or companion-driver code.

## Dependencies
The header directly includes `<linux/kbuild.h>`, `<linux/types.h>`, so users inherit those type definitions and helper macros.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/platform_data/pm33xx.h` is included by legacy board files, platform-device setup code, or the matching power management driver so both sides agree on the platform data layout.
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
