# Research: sources/linux/lib/vdso/Makefile

## Purpose
This Makefile adds generic vDSO datastore support to the build when generic vDSO support is configured.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_HAVE_GENERIC_VDSO) += datastore.o`.

## Control Flow
There is no runtime control flow. Kbuild includes `datastore.o` when `CONFIG_HAVE_GENERIC_VDSO=y` or `m` in the relevant build context.

## Dependencies
The file depends on Kbuild variable expansion and the `CONFIG_HAVE_GENERIC_VDSO` symbol declared in the adjacent Kconfig file.

## Integration Points
It integrates `sources/linux/lib/vdso/datastore.c` into the generic vDSO build path. Architecture-specific vDSO makefiles can include additional sources through `Makefile.include`.

## Risks
If `CONFIG_HAVE_GENERIC_VDSO` is selected but datastore support is incompatible with an architecture's vvar mapping assumptions, vDSO data-page setup can fail at build or boot.

## Test/Build Signals
The build signal is whether `datastore.o` appears in the object list for generic-vDSO configurations and compiles cleanly.
