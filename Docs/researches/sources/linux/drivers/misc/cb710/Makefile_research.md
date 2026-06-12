# Research: sources/linux/drivers/misc/cb710/Makefile

## Purpose
This Makefile defines how the ENE CB710 card-reader support is compiled.

## Important APIs/data structures
The important build variables are `ccflags-$(CONFIG_CB710_DEBUG)`, `obj-$(CONFIG_CB710_CORE)`, `cb710-y`, and `cb710-$(CONFIG_CB710_DEBUG)`. The composite module/object is `cb710.o`, built from `core.o` and `sgbuf2.o`, with optional `debug.o`.

## Control flow
There is no runtime control flow. Kbuild evaluates configuration symbols, adds `-DDEBUG` when debug is enabled, and composes the `cb710` object from the listed object files.

## Dependencies
The Makefile depends on Kconfig symbols from `cb710/Kconfig`, especially `CONFIG_CB710_CORE` and `CONFIG_CB710_DEBUG`. The source objects depend on kernel PCI, platform-device, scatterlist, and CB710 public headers.

## Integration points
This file links `core.c` and `sgbuf2.c` into the same driver and optionally links `debug.c`. That makes exported helpers from `sgbuf2.c` and optional register-dump support available with the core module.

## Risks
If `debug.o` is not included, callers must not assume `cb710_dump_regs()` debug support is present unless the relevant configuration is set. The file is small, so most risks come from mismatching object membership with Kconfig options.

## Test/build signals
The expected build signal is a `cb710` module/object containing `core.o` and `sgbuf2.o`. With `CONFIG_CB710_DEBUG=y`, compiler invocations should include `-DDEBUG` and `debug.o` should be part of the composite object.
