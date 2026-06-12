# Research: sources/linux/net/mac802154/Makefile

## Purpose

`Makefile` describes how the mac802154 SoftMAC stack is built from its component object files.

## Important APIs and Data Structures

- `obj-$(CONFIG_MAC802154) += mac802154.o` ties the aggregate object to the Kconfig option.
- `mac802154-objs` lists component objects: `main.o`, `rx.o`, `tx.o`, `mac_cmd.o`, `mib.o`, `iface.o`, `llsec.o`, `util.o`, `cfg.o`, `scan.o`, and `trace.o`.
- `CFLAGS_trace.o := -I$(src)` adds the source directory include path for trace generation.

## Control Flow

There is no runtime control flow. Kbuild collects the listed objects into `mac802154.o` when `CONFIG_MAC802154` is enabled.

## Dependencies

The file depends on Kbuild conventions and the source files named in `mac802154-objs`. Trace compilation depends on local headers under the source directory.

## Integration Points

The Kconfig option controls whether this Makefile contributes mac802154 to the build. The object list defines the stack modules that provide configuration, interface, transmit, receive, LLSEC, scan, and trace functionality.

## Risks

Adding a source file without updating `mac802154-objs` leaves code unbuilt. Removing or renaming any listed object breaks builds. Trace include flags are narrow; generated trace code may fail if include assumptions change.

## Test and Build Signals

Build signals include successful built-in and module builds of `mac802154.o`, correct compilation of `trace.o`, and linker resolution across the listed component objects.
