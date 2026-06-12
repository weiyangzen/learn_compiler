# Research: sources/linux/include/linux/pm_clock.h

## Purpose
Defines PM clock helper APIs for attaching device clocks to runtime and system sleep power-management flows.

## Important APIs and Data Structures
- Data structures: `struct pm_clk_notifier_block`.
- Macros/constants: `USE_PM_CLK_RUNTIME_OPS`, `USE_PM_CLK_RUNTIME_OPS`, `pm_clk_suspend`, `pm_clk_resume`. These are primarily constant/helper macro values used by callers and consumers.
- Functions/prototypes: `pm_clk_runtime_suspend()`, `pm_clk_runtime_resume()`, `pm_clk_init()`, `pm_clk_create()`, `pm_clk_destroy()`, `pm_clk_add()`, `pm_clk_add_clk()`, `of_pm_clk_add_clks()`, `pm_clk_remove_clk()`, `pm_clk_suspend()`, `pm_clk_resume()`, `devm_pm_clk_create()`, `pm_clk_add_notifier()`, `pm_clk_no_clocks()`.
- `struct pm_clk_notifier_block` notable fields include `nb`, `pm_domain`, `con_ids`; these are the fields most likely to define the driver contract.

## Control Flow
This header does not own a runtime loop; it defines entry points and configuration that shape control flow in the consuming driver. Inline helpers or prototypes route callers into implementation files selected by Kconfig and link-time objects.
Conditional inline stubs are part of the build-time control flow: callers can compile when a feature is disabled, while enabled builds bind to the real implementation.

## Dependencies
The header directly includes `<linux/device.h>`, `<linux/notifier.h>`, so users inherit those type definitions and helper macros.
Kconfig symbols referenced in this file: `CONFIG_HAVE_CLK`, `CONFIG_PM`, `CONFIG_PM_CLK`.
Several declarations intentionally reference kernel framework types such as devices, resources, GPIOs, regulators, clocks, IRQs, or subsystem-specific descriptors; those relationships are resolved by the included headers or by forward declarations.

## Integration Points
- Main integration surface: `sources/linux/include/linux/pm_clock.h` is included by legacy board files, platform-device setup code, or the matching clock, and power management driver so both sides agree on the platform data layout.
- Platform data typically travels through `struct device.platform_data`, `platform_device_register_*()` data payloads, MFD cell data, or subsystem registration helpers before the driver consumes it at probe time.
- This public kernel header is meant for cross-subsystem include use, so changes affect every compilation unit that includes it, not just one driver directory.

## Risks
- Structure layout changes can break board files and drivers that initialize fields positionally or embed these structures in other platform data.
- Flag and constant values are ABI-like within the kernel source tree; reusing bits or changing numeric values can silently alter hardware setup.
- Inline disabled-feature stubs must preserve caller expectations for return values and side effects, or disabled Kconfig builds will behave differently from enabled builds.

## Test and Build Signals
- Header parse coverage comes from compiling every consumer that includes this file; there is no standalone runtime test in the header itself.
- The file has an include guard, which protects repeated inclusion in large platform builds.
- The file carries an SPDX license tag, so license scanning should recognize it without relying on long boilerplate.
- Prototype changes should be validated with the implementation object that defines the functions and at least one caller build.
- For platform-data changes, useful build signals are architecture or board defconfigs that instantiate the affected device plus the subsystem driver configuration.
