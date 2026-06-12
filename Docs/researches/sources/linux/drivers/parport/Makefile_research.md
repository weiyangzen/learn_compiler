# Research: sources/linux/drivers/parport/Makefile

## Purpose

This Makefile maps parport Kconfig symbols to kernel objects and defines the composition of the core `parport` module. It is the build glue connecting the parport subsystem, IEEE 1284 support files, and low-level hardware drivers.

## Important APIs/Data Structures

- `parport-objs` always includes `share.o`, `ieee1284.o`, `ieee1284_ops.o`, and `procfs.o`.
- When `CONFIG_PARPORT_1284=y`, `daisy.o` and `probe.o` are appended to `parport-objs`.
- `obj-$(CONFIG_...)` entries map low-level driver symbols to modules or built-in objects.

## Control Flow

- The core object list is assembled first.
- A make-time conditional appends daisy-chain and probe support only for built-in IEEE 1284 support.
- Kbuild then emits `parport.o` for `CONFIG_PARPORT` and separate hardware driver objects for each selected low-level driver.

## Dependencies

- Depends on Kconfig symbols defined in `drivers/parport/Kconfig`.
- Depends on source files in the same directory, including core files not listed in this work item such as `share.c`, `procfs.c`, and `probe.c`.
- Uses standard Linux Kbuild object-list semantics.

## Integration Points

- `parport.o` collects the core subsystem used by all low-level drivers.
- `parport_cs.o` depends on PCMCIA and PC-style support through Kconfig.
- Platform objects such as `parport_amiga.o`, `parport_atari.o`, `parport_gsc.o`, `parport_ip32.o`, and `parport_mfc3.o` integrate architecture-specific port operations with the shared parport core.

## Risks

- `daisy.o` and `probe.o` are only included when `CONFIG_PARPORT_1284` is exactly `y`, so module-style expectations around IEEE 1284 support need attention.
- Missing a Kconfig-to-object mapping would silently omit a driver from builds.
- The core `parport-objs` list assumes `ieee1284.c` and `ieee1284_ops.c` compile even when advanced `CONFIG_PARPORT_1284` paths are disabled.

## Test/Build Signals

- Build signal: `CONFIG_PARPORT=m` should produce `parport.ko`; selected driver symbols should produce their respective modules.
- Feature signal: enabling `CONFIG_PARPORT_1284=y` should add daisy-chain and probe symbols to the core parport object.
- Regression signal: unresolved parport operation symbols indicate a mismatch between this Makefile and low-level driver operation tables.
