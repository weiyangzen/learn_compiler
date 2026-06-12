# Research: sources/linux/drivers/media/platform/amlogic/c3/mipi-adapter/Makefile

## Purpose

This Makefile connects the C3 MIPI adapter Kconfig option to its object file. It is intentionally small and only builds the adapter implementation when `CONFIG_VIDEO_C3_MIPI_ADAPTER` is enabled.

## Important APIs/Data Structures

- `obj-$(CONFIG_VIDEO_C3_MIPI_ADAPTER) += c3-mipi-adap.o` is the sole build rule.
- The object name corresponds to `c3-mipi-adap.c`.
- The SPDX line marks the file as GPL-2.0-only.

## Control Flow

- During kernel build, Kbuild expands `obj-y` or `obj-m` depending on the value of `CONFIG_VIDEO_C3_MIPI_ADAPTER`.
- When the symbol is disabled, no adapter object is compiled from this directory.
- When built as a module, the object contributes to the generated module for the platform driver.

## Dependencies

- Depends on `VIDEO_C3_MIPI_ADAPTER` being defined by the directory's Kconfig file.
- Relies on Kbuild's standard object aggregation rules.
- The object itself depends on media, V4L2, OF, runtime PM, and clock APIs through the C source.

## Integration Points

- Integrates the C3 MIPI adapter source into the larger media platform driver build.
- The generated object contains the `module_platform_driver(c3_mipi_adap_driver)` registration.
- It is paired with the Kconfig help and dependencies in the same directory.

## Risks

- Any source rename must update this Makefile or the Kconfig-selected build will fail.
- There are no per-object flags or multi-object aggregation, so all implementation must remain in `c3-mipi-adap.c` unless this file is expanded.
- Build success does not imply runtime probe success because DT resources and graph endpoints are not represented here.

## Test/Build Signals

- Build signal: enabling `CONFIG_VIDEO_C3_MIPI_ADAPTER` should compile `c3-mipi-adap.o`.
- Module signal: with `m`, the resulting module should include the C3 MIPI adapter platform driver metadata.
- Clean signal: disabling the config should omit this object from the build.
