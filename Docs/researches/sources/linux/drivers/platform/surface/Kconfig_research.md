# Research: sources/linux/drivers/platform/surface/Kconfig

## Purpose
This Kconfig file defines the Microsoft Surface platform driver menu and the selectable Surface-specific platform drivers. It gates the whole submenu behind `SURFACE_PLATFORMS` and includes the Surface Aggregator subsystem Kconfig.

## Important APIs and Data Structures
- `menuconfig SURFACE_PLATFORMS` enables visibility of Surface platform options on ARM64, X86, or COMPILE_TEST builds.
- Driver options include Surface 3 WMI, Surface 3 power operation region, Surface ACPI Notify, Aggregator cdev/hub/registry/tablet switch, DTX, GPE/lid, hot-plug, platform profile, and Surface Pro 3/4 buttons.
- Dependencies express required subsystems such as ACPI, WMI, DMI, INPUT, SPI, I2C, GPIOLIB, and Surface Aggregator bus/core.
- `source "drivers/platform/surface/aggregator/Kconfig"` composes in the SSAM core and bus options.

## Control Flow
Kconfig evaluation first decides whether `SURFACE_PLATFORMS` is enabled. If it is disabled, all nested options are skipped. If enabled, each driver option becomes selectable only when its dependencies are satisfied, and the aggregator Kconfig adds its own submenu/options.

## Dependencies
- Top-level platform architecture dependency: `ARM64 || X86 || COMPILE_TEST`.
- Several entries depend on `SURFACE_AGGREGATOR` and sometimes `SURFACE_AGGREGATOR_BUS`.
- `SURFACE_PLATFORM_PROFILE` selects `ACPI_PLATFORM_PROFILE`.

## Integration Points
- Pairs with `drivers/platform/surface/Makefile` to translate selected configs into built objects.
- Aggregator-related clients depend on the SSAM core defined in `aggregator/Kconfig`.
- Help text documents which Surface generations/devices need specific drivers.

## Risks
- Misconfigured dependencies can hide required drivers or allow builds without required subsystems.
- Some functionality requires both registry/hub modules and the actual client drivers; enabling only one side can leave devices uninstantiated.
- The top-level default `y` on ARM64/X86 exposes options but does not build code by itself, which can be misunderstood.

## Test and Build Signals
- `make menuconfig` or Kconfig parsing should show these entries under Microsoft Surface platform drivers.
- Build output should include objects listed in `drivers/platform/surface/Makefile` when matching configs are enabled.
- COMPILE_TEST coverage can validate dependency correctness beyond Surface hardware.
