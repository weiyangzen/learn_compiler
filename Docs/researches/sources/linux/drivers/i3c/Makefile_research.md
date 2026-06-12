# Research: sources/linux/drivers/i3c/Makefile

## Purpose
This Makefile builds the I3C core object and descends into the master-controller driver directory when `CONFIG_I3C` is enabled.

## Important APIs/Data Structures
- `i3c-y := device.o master.o` links the public device API and core master/bus implementation into one `i3c.o`.
- `obj-$(CONFIG_I3C) += i3c.o` includes the core object.
- `obj-$(CONFIG_I3C) += master/` includes hardware master drivers.

## Control Flow
There is no runtime flow. Build-time selection composes `device.o` and `master.o` into the I3C core and then applies master-driver selections from the subdirectory Makefile.

## Dependencies
- Driven entirely by `CONFIG_I3C`.
- Depends on the top-level Kconfig selecting I2C because `master.o` exposes an I2C adapter compatibility layer.

## Integration Points
- Produces the module named `i3c` when I3C is modular.
- The master subdirectory is only considered when the core is present.

## Risks
- Any exported symbol used by master drivers must be present in `device.o` or `master.o`; missing composition here breaks all I3C controller builds.
- The master subdirectory is coupled to the core configuration, so no controller can build without the core.

## Test/Build Signals
- Build `CONFIG_I3C=y` and `CONFIG_I3C=m`.
- Confirm `device.o` and `master.o` both enter `i3c.o`.
- Enable representative master drivers to verify subdirectory traversal.
