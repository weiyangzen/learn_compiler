# Research: sources/linux/drivers/resctrl/Makefile

## Purpose

This Makefile defines how the ARM64 MPAM driver object is assembled from the resctrl directory sources.

## Important APIs/Data Structures

- `obj-$(CONFIG_ARM64_MPAM_DRIVER) += mpam.o` builds the aggregate MPAM object when the driver is enabled.
- `mpam-y += mpam_devices.o` always includes the device discovery/control implementation in `mpam.o`.
- `mpam-$(CONFIG_ARM64_MPAM_RESCTRL_FS) += mpam_resctrl.o` conditionally links the resctrl filesystem integration.
- `ccflags-$(CONFIG_ARM64_MPAM_DRIVER_DEBUG) += -DDEBUG` enables debug logging for compilation units in this directory when requested.

## Control Flow

The kernel build system evaluates configuration symbols and constructs `mpam.o` from mandatory and optional object lists. The resctrl glue is linked only when the hidden Kconfig symbol says MPAM and `RESCTRL_FS` are both active.

## Dependencies

The file depends on Kbuild aggregate-object semantics and the configuration symbols declared in the companion Kconfig.

## Integration Points

This is the build bridge between `drivers/resctrl/Kconfig` options and source files `mpam_devices.c`, `mpam_resctrl.c`, and the test files included by those C files under KUnit configuration.

## Risks

- KUnit tests are included from C sources rather than listed here, so it is easy to miss test compilation when reading only the Makefile.
- `-DDEBUG` applies at directory compilation scope for matching config, so debug output behavior is controlled outside the source code.

## Test/Build Signals

With `CONFIG_ARM64_MPAM_DRIVER=y`, `mpam_devices.o` should be compiled and linked into `mpam.o`. With `CONFIG_ARM64_MPAM_RESCTRL_FS=y`, `mpam_resctrl.o` should also be linked. With debug enabled, compiler invocations should include `-DDEBUG`.
