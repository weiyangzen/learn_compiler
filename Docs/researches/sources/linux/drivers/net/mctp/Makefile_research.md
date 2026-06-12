# Research: sources/linux/drivers/net/mctp/Makefile

## Purpose

`drivers/net/mctp/Makefile` maps MCTP transport Kconfig symbols to driver objects. It is the build-system counterpart to `drivers/net/mctp/Kconfig`.

## Important APIs/data structures

- `obj-$(CONFIG_MCTP_SERIAL) += mctp-serial.o`
- `obj-$(CONFIG_MCTP_TRANSPORT_I2C) += mctp-i2c.o`
- `obj-$(CONFIG_MCTP_TRANSPORT_I3C) += mctp-i3c.o`
- `obj-$(CONFIG_MCTP_TRANSPORT_USB) += mctp-usb.o`

These are standard kbuild object lists: `y` links the object built-in, `m` builds a module, and empty omits it.

## Control flow

During kbuild, each `obj-$()` expression expands according to the resolved Kconfig value. There is no additional ordering, composite object definition, or test object entry in this file.

## Dependencies

The Makefile relies entirely on Kconfig to enforce dependencies for serial, I2C, I3C, and USB transports. It does not include conditional subdirectories or extra compiler flags.

## Integration points

- Consumes symbols defined in `drivers/net/mctp/Kconfig`.
- Produces transport module names matching the object stems: `mctp-serial`, `mctp-i2c`, `mctp-i3c`, and `mctp-usb`.
- Integrates with the parent `drivers/net` build once the MCTP directory is reached by the parent Makefile.

## Risks

- Adding a new Kconfig transport without a matching `obj-$(CONFIG_...)` line would make the option non-building.
- Adding an object line without a Kconfig dependency can create unsupported builds.
- There is no explicit entry for `MCTP_SERIAL_TEST`; test code must be built from another object or integrated into the serial object when enabled.

## Test/build signals

- Build matrix checks should confirm each enabled transport emits the expected built-in object or module.
- `make M=drivers/net/mctp` style module builds should include only selected `m` objects.
- Kconfig/Makefile consistency checks should compare all `CONFIG_MCTP_*` transport symbols against object entries.
