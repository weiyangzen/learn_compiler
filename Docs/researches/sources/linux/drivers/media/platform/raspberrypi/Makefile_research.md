# Research: sources/linux/drivers/media/platform/raspberrypi/Makefile

## Purpose
This Makefile descends into the Raspberry Pi media platform driver subdirectories so their own config-gated objects can be built.

## Important APIs/data structures
There are no runtime APIs. The important build directives are `obj-y += pisp_be/` and `obj-y += rp1-cfe/`, which always visit the two subdirectories from the media platform build.

## Control flow
Kbuild enters this directory and recurses into both child directories. The child Makefiles then decide whether to emit `pisp-be.o` or `rp1-cfe.o` based on their Kconfig symbols.

## Dependencies
This file depends on the matching child directories and their Makefiles. Actual driver dependencies are expressed in the child Kconfig files, not here.

## Integration points
It links the top-level Raspberry Pi media platform directory to the PiSP BE and RP1 CFE build units. The unconditional recursion pairs with config-gated object lines in the child Makefiles.

## Risks
The principal risk is mismatch between Kconfig source paths and Makefile recursion paths. Removing a child directory or renaming it without updating this file breaks builds that enter this directory.

## Test/build signals
`make drivers/media/platform/raspberrypi/` should recurse into both subdirectories. With the relevant config symbols enabled, Kbuild should produce the child module objects from those directories.
