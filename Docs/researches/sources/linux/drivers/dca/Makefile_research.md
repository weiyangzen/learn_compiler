# Research: sources/linux/drivers/dca/Makefile

## Purpose

This Makefile defines the DCA subsystem’s build composition. It builds a single composite object, `dca.o`, from the core service implementation and the sysfs support layer when `CONFIG_DCA` is enabled.

## Important APIs/Data Structures

- The key declarations are `obj-$(CONFIG_DCA) += dca.o` and `dca-objs := dca-core.o dca-sysfs.o`.
- This split shows that sysfs support is not optional within DCA; it is part of the same composite object as the provider/requester service core.

## Control Flow

At build time, enabling `CONFIG_DCA` causes kbuild to compile `dca-core.o` and `dca-sysfs.o` and link them into `dca.o`. Disabling `CONFIG_DCA` removes the entire subsystem from the build.

## Dependencies

- The `CONFIG_DCA` symbol from `drivers/dca/Kconfig`.
- Standard kbuild multi-object module rules.

## Integration Points

- Ties the Kconfig symbol to the implementation files analyzed below.
- Ensures the sysfs helper code is always present whenever the service module is built.

## Risks

- If `dca-sysfs.o` were omitted from the composite object, provider registration would still exist but class-device creation would fail at runtime.

## Test/Build Signals

- Build signal: successful linkage of `dca.o` with both source objects when `CONFIG_DCA` is enabled.
- Runtime signal: DCA startup plus visible provider/requester devices in sysfs implies both pieces were built and initialized.

