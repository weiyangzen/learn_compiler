# Research: sources/linux/arch/arm64/boot/dts/socionext/Makefile

## Purpose
This Makefile registers Socionext UniPhier DTBs for arm64 builds.

## Important APIs/data structures
It uses one multiline `dtb-$(CONFIG_ARCH_UNIPHIER) += ...` assignment to describe the supported reference and global board outputs, including gadget-mode variants.

## Control flow
Kbuild expands the list when `CONFIG_ARCH_UNIPHIER` is enabled and builds the corresponding DTBs.

## Dependencies
It depends on the UniPhier architecture symbol and on the listed DTS source files existing under the same subtree.

## Integration points
This file is the entry point that makes UniPhier board descriptions show up in the arm64 `dtbs` target.

## Risks
The main risk is manifest drift when DTS filenames change or new boards are added. The gadget variants also rely on clear naming so consumers understand they are separate build artifacts.

## Test/build signals
The expected signal is successful creation of the listed `uniphier-*` DTBs when `CONFIG_ARCH_UNIPHIER` is active.
