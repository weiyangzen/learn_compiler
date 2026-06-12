# Research: sources/linux/drivers/media/platform/chips-media/Makefile

## Purpose
This Makefile directs kbuild to descend into Chips&Media codec driver subdirectories.

## Important APIs/data structures
The relevant build rules are `obj-y += coda/` and `obj-y += wave5/`. These are kbuild directory traversal directives rather than runtime APIs.

## Control flow
kbuild always enters the `coda/` and `wave5/` subdirectories when this directory is visited. Individual objects inside those directories are then gated by their local Kconfig symbols.

## Dependencies
This file depends on the presence of `coda/` and `wave5/` subdirectories with their own Makefiles. In the listed subset, only `coda/Makefile` is included for analysis.

## Integration points
It connects the parent media platform build tree to Chips&Media codec families. The Coda subdirectory handles `VIDEO_CODA` and `VIDEO_IMX_VDOA` object selection.

## Risks
Because traversal is unconditional, missing subdirectories or broken child Makefiles fail the build even if no child driver is enabled. Actual driver dependency gating must be correct in child Kconfig/Makefile files.

## Test/build signals
Build logs should enter the `coda` and `wave5` directories. Enabling Coda options should produce Coda objects through the child Makefile.
