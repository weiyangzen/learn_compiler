# Research: sources/linux/drivers/platform/surface/Makefile

## Purpose
This Makefile maps Surface platform Kconfig symbols to object files and subdirectories. It is the build glue for the Surface platform driver family.

## Important APIs and Data Structures
- `obj-$(CONFIG_SURFACE_AGGREGATOR) += aggregator/` descends into the SSAM aggregator subdirectory when the core is enabled.
- Each other `obj-$(CONFIG_...) += ...o` line builds the corresponding module or built-in object, such as `surface3-wmi.o`, `surface_acpi_notify.o`, `surface_aggregator_cdev.o`, and `surface_platform_profile.o`.

## Control Flow
Kbuild evaluates the selected config symbols and includes only the matching objects. If `CONFIG_SURFACE_AGGREGATOR` is enabled, the aggregator subdirectory Makefile is evaluated to build the core bundle.

## Dependencies
- Depends on config symbols defined in `drivers/platform/surface/Kconfig` and `drivers/platform/surface/aggregator/Kconfig`.
- Uses standard Linux Kbuild `obj-*` conventions.

## Integration Points
- Couples Kconfig driver selections to actual compilation units.
- Integrates aggregator core as a subdirectory rather than a single local object.
- Surface Aggregator client modules are built alongside non-aggregator Surface platform drivers.

## Risks
- A Kconfig symbol without a matching object line would silently not build; this file must stay synchronized with Kconfig.
- Object naming determines module names for tristate builds, so renames have user-visible module-loading impact.

## Test and Build Signals
- Kernel build logs should include selected Surface objects.
- Enabling `CONFIG_SURFACE_AGGREGATOR` should recurse into `drivers/platform/surface/aggregator`.
- `make M=drivers/platform/surface` can validate local Kbuild wiring when dependencies are available.
