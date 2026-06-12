# Research: sources/linux/drivers/greybus/Makefile

## Purpose

This Makefile builds the Greybus core aggregate object and optional Greybus host-controller drivers.

## Important APIs/Data Structures

- `greybus-y` lists core objects: core, debugfs, host-device, manifest, module, interface, bundle, connection, control, SVC, watchdog, and operation.
- `obj-$(CONFIG_GREYBUS) += greybus.o` builds the core.
- `ccflags-y += -I$(src)` makes local trace headers available.
- `obj-$(CONFIG_GREYBUS_BEAGLEPLAY)` and `obj-$(CONFIG_GREYBUS_ES2)` build optional drivers.
- `gb-es2-y := es2.o` defines the ES2 aggregate.

## Control Flow

- Kbuild links the listed `greybus-y` objects into `greybus.o` when the core option is enabled.
- Optional config symbols add transport-specific objects.

## Dependencies

- Kconfig symbols from `drivers/greybus/Kconfig`.
- Source files listed in `greybus-y`, including assigned files `bundle.c`, `connection.c`, and `control.c`.
- Local include path supports Greybus trace event headers.

## Integration Points

- The Greybus core module exports APIs used by Greybus protocol drivers.
- Host-controller drivers link alongside or against the core depending on configuration.

## Risks

- Omitting a core object can produce unresolved symbols or partially functional Greybus core behavior.
- Trace include path is local; moving trace headers requires updating `ccflags-y`.
- Adding new Greybus core source files requires updating `greybus-y`.

## Test/Build Signals

- `CONFIG_GREYBUS=y/m` should compile and link `greybus.o` from all listed core objects.
- Optional host-driver symbols should add their respective objects.
- Link errors usually indicate object-list drift or missing exported symbols.
