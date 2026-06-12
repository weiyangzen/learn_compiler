# Research: sources/linux/arch/arm64/boot/dts/tesla/Makefile

## Purpose
This Makefile adds the Tesla FSD evaluation-board DTB to the arm64 DTS build.

## Important APIs/data structures
It uses a single multiline `dtb-$(CONFIG_ARCH_TESLA_FSD) += fsd-evb.dtb` declaration. The config symbol is the key integration contract.

## Control flow
Kbuild emits `fsd-evb.dtb` whenever `CONFIG_ARCH_TESLA_FSD` is enabled.

## Dependencies
It depends on the FSD board DTS source and the Tesla architecture symbol.

## Integration points
This file is the manifest layer connecting Tesla FSD DTS sources to `make dtbs`.

## Risks
The risk is low but straightforward: a board rename or additional FSD board variant can be missed because the file is so small.

## Test/build signals
The build signal is the presence of `fsd-evb.dtb` in Tesla-enabled arm64 DTB builds.
