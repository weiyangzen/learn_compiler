# Research: sources/linux/drivers/sh/maple/Makefile

## Purpose
Builds the Dreamcast Maple bus driver when Maple support is selected.

## Important APIs/Data Structures
The only object rule is `obj-$(CONFIG_MAPLE) := maple.o`.

## Control Flow
There is no runtime control flow. Kbuild compiles `maple.c` into the kernel or a module according to `CONFIG_MAPLE`.

## Dependencies
Depends on the parent `drivers/sh/Makefile` entering this directory and on the `CONFIG_MAPLE` symbol.

## Integration Points
Connects the Maple bus implementation to the SH driver build. The resulting object exports Maple driver registration and packet APIs used by Maple peripheral drivers.

## Risks
No auxiliary objects are listed, so all Maple bus support must remain in `maple.c` or be added here. A missing `CONFIG_MAPLE` selection excludes the bus entirely.

## Test/Build Signals
Build with `CONFIG_MAPLE=y` or `m` and verify `maple.o` compiles and links with the Dreamcast hardware headers it includes.
