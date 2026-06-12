# Research: sources/linux/drivers/hsi/Makefile

## Purpose
This Makefile selects the core HSI subsystem objects and always descends into the HSI controller and client subdirectories for their own conditional builds.

## Important APIs/Data Structures
- `obj-$(CONFIG_HSI) += hsi.o` builds the HSI core composite object when HSI is enabled.
- `hsi-objs := hsi_core.o` makes `hsi_core.o` the base object inside `hsi.o`.
- `hsi-$(CONFIG_HSI_BOARDINFO) += hsi_boardinfo.o` conditionally adds board-info support.
- `obj-y += controllers/` and `obj-y += clients/` recurse into subdirectories.

## Control Flow
There is no runtime flow. Kbuild expands the composite `hsi.o` according to configuration symbols and evaluates the controller/client subdirectory Makefiles for their own selected objects.

## Dependencies
- Consumes `CONFIG_HSI` and `CONFIG_HSI_BOARDINFO` from HSI Kconfig.
- Depends on subordinate Makefiles in `controllers/` and `clients/`.

## Integration Points
- Connects top-level HSI Kconfig selection to compiled HSI core code.
- Provides the build path for client modules such as `nokia-modem.o`, `cmt_speech.o`, and `hsi_char.o` through `clients/Makefile`.

## Risks
- Recursing into clients/controllers with `obj-y` means subdirectory Makefiles must correctly guard each object with configuration symbols.
- Removing `hsi_boardinfo.o` from the composite when `HSI_BOARDINFO` is enabled would break board-info registration support.

## Test/Build Signals
- Kernel builds with `CONFIG_HSI=y` should produce `drivers/hsi/hsi.o`.
- Builds with `CONFIG_HSI_BOARDINFO=y` should include `hsi_boardinfo.o` in the composite.
- Module builds for HSI clients/controllers verify that subdirectory recursion remains intact.
