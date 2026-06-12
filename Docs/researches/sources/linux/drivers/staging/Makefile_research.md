# Research: sources/linux/drivers/staging/Makefile

## Purpose
Maps staging Kconfig symbols to built subdirectories, including unconditional media traversal and conditional fbtft/axis-fifo traversal.

## Important APIs/Data Structures
Uses kernel build `obj-y` and `obj-$(CONFIG_...)` assignments. Relevant entries are `obj-$(CONFIG_FB_TFT) += fbtft/` and `obj-$(CONFIG_XIL_AXIS_FIFO) += axis-fifo/`.

## Control Flow
During kbuild, enabled config symbols add their directories to the build. Disabled symbols omit those subtrees.

## Dependencies
Depends on symbols defined by sourced staging Kconfig files and on each subdirectory exposing its own Makefile.

## Integration Points
Connects the top-level staging directory to the actual fbtft and axis-fifo build products.

## Risks
Kconfig/Makefile symbol mismatch silently prevents expected objects from building. Unconditional `media/` traversal means that subtree must remain build-system valid regardless of driver choices.

## Test/Build Signals
Check `make drivers/staging/` or a kernel build with selected symbols and confirm expected objects enter the build.
