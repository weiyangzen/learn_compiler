# Research: sources/linux/drivers/pnp/Makefile

## Purpose
This Makefile assembles the core PNP subsystem object and descends into optional protocol backends.

## Important APIs/data structures
- `obj-y := pnp.o` builds the composite core object.
- `pnp-y := core.o card.o driver.o resource.o manager.o support.o interface.o quirks.o` lists the core implementation files.
- Optional directories are selected by `CONFIG_PNPACPI`, `CONFIG_PNPBIOS`, and `CONFIG_ISAPNP`.
- `system.o` is appended after protocol directories so system resource initialization runs after pnpacpi/pnpbios setup.

## Control flow
At build time, the core object is always built when the directory is included. Protocol subdirectories are entered only for their configuration symbols.

## Dependencies
Kconfig ensures protocol symbols have the necessary ACPI, ISA, X86, and procfs dependencies.

## Integration points
The Makefile ties the PNP bus, resource manager, sysfs interface, quirks, and protocol drivers into one subsystem.

## Risks
Ordering matters for `system.o`; moving it before protocol initialization could change platform resource claiming. Missing a core file in `pnp-y` can produce unresolved symbols or incomplete PNP behavior.

## Test/build signals
Expected build output includes `pnp.o` composed from the listed core objects and optional `pnpacpi/`, `pnpbios/`, or `isapnp/` subdirectory objects when configured.
