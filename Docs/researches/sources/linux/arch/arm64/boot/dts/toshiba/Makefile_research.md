# Research: sources/linux/arch/arm64/boot/dts/toshiba/Makefile

## Purpose
This Makefile registers Toshiba Visconti DTBs for arm64 builds.

## Important APIs/data structures
It uses two `dtb-$(CONFIG_ARCH_VISCONTI) += ...` lines to map the Visconti architecture symbol to the supported board outputs.

## Control flow
Kbuild includes these DTBs when `CONFIG_ARCH_VISCONTI` is set and builds them through the normal dtc path.

## Dependencies
It depends on the Visconti DTS source files and the architecture config symbol.

## Integration points
This file connects the Toshiba DTS subtree to the arm64 boot artifact set.

## Risks
The risk surface is small: manifest drift or filename mismatch can remove a board from produced artifacts.

## Test/build signals
Successful output of `tmpv7708-rm-mbrc.dtb` and `tmpv7708-visrobo-vrb.dtb` is the direct signal.
