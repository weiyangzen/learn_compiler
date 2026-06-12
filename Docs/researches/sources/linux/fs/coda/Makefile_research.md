# Research: sources/linux/fs/coda/Makefile

## Purpose
This Makefile defines how the Coda filesystem is built from its component objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_CODA_FS) += coda.o` ties the final object to the Kconfig tristate.
- `coda-objs` lists the base object files: `psdev.o`, `cache.o`, `cnode.o`, `inode.o`, `dir.o`, `file.o`, `upcall.o`, `coda_linux.o`, `symlink.o`, and `pioctl.o`.
- `coda-$(CONFIG_SYSCTL) += sysctl.o` conditionally adds sysctl support.
- A commented `ccflags-y` line shows optional debug defines.

## Control Flow
Kbuild expands `CONFIG_CODA_FS` to decide whether to build `coda.o`. The listed objects are linked together into that final built-in or modular object. If `CONFIG_SYSCTL` is enabled, `sysctl.o` is added to the same composite object.

## Dependencies
The Makefile depends on `CONFIG_CODA_FS` from `Kconfig` and `CONFIG_SYSCTL` from the broader kernel configuration. It assumes the listed source files are present in the same directory.

## Integration Points
This is the build integration point for all Coda implementation files. The module name described in Kconfig follows from the final `coda.o` target.

## Risks
Object-list drift can omit a source file from the final filesystem or include one without its config dependency. Enabling the commented debug flags would alter logging and allocation debugging across the Coda object.

## Test/Build Signals
Build tests should verify built-in and module configurations, with and without `CONFIG_SYSCTL`, and confirm that every symbol referenced across Coda objects is satisfied by the composite object list.
