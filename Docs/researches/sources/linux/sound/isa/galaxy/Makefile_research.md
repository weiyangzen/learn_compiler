# Research: sources/linux/sound/isa/galaxy/Makefile

## Purpose

This Makefile wires the Aztech Sound Galaxy ISA drivers into the ALSA build. It builds separate modules for the AZT1605 and AZT2316 wrappers, each of which includes the shared `galaxy.c` implementation with different chip constants.

## Important APIs/Data Structures

- `snd-azt1605-y := azt1605.o` defines the object list for the AZT1605 module.
- `snd-azt2316-y := azt2316.o` defines the object list for the AZT2316 module.
- `obj-$(CONFIG_SND_AZT1605)` and `obj-$(CONFIG_SND_AZT2316)` connect Kconfig symbols to the two module targets.

## Control Flow

Kbuild evaluates the selected config symbols. If `CONFIG_SND_AZT1605` is enabled, `azt1605.o` is linked into `snd-azt1605.o`; if `CONFIG_SND_AZT2316` is enabled, `azt2316.o` is linked into `snd-azt2316.o`. The wrappers pull in `galaxy.c` at compile time, so the shared implementation is compiled separately for each device family.

## Dependencies

- Depends on Linux Kbuild and ALSA ISA sound Kconfig symbols.
- The object files depend on `azt1605.c`, `azt2316.c`, and their included shared body `galaxy.c`.
- The actual driver dependencies are carried by the C files: ALSA WSS, MPU-401, OPL3, ISA, and I/O helpers.

## Integration Points

- This Makefile is included by the parent ISA sound Makefile.
- It provides top-level module names consumed by module loading and Kconfig-generated build rules.
- Separate module targets allow each wrapper to define `CRD_NAME`, `DRV_NAME`, `DEV_NAME`, DSP version, and config-register layout before including `galaxy.c`.

## Risks

- Because `galaxy.c` is included by wrappers, adding it as a standalone object here would create duplicate or incorrectly parameterized module code.
- Build breakage can occur if one wrapper changes required macros without keeping the shared body compatible.
- Kconfig symbol mismatches would silently omit a driver even when the source compiles.

## Test/Build Signals

- Build with `CONFIG_SND_AZT1605=m` and `CONFIG_SND_AZT2316=m` and confirm `snd-azt1605` and `snd-azt2316` modules are produced.
- A dependency check should show only wrapper objects in each module, with no separate `galaxy.o`.
- Compile both modules after shared `galaxy.c` changes because the same body is compiled under two macro sets.
