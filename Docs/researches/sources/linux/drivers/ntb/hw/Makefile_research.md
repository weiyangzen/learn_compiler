# Research: sources/linux/drivers/ntb/hw/Makefile

## Purpose
This Makefile dispatches the NTB hardware driver build to enabled hardware subdirectories.

## Important APIs/Data Structures
The build variables are `obj-$(CONFIG_NTB_AMD)`, `obj-$(CONFIG_NTB_IDT)`, `obj-$(CONFIG_NTB_INTEL)`, `obj-$(CONFIG_NTB_EPF)`, and `obj-$(CONFIG_NTB_SWITCHTEC)`.

## Control Flow
Kbuild enters each listed subdirectory only when the corresponding hardware Kconfig symbol is enabled.

## Dependencies
It depends on symbols from the hardware Kconfig files sourced by `hw/Kconfig`.

## Integration Points
This file connects hardware Kconfig selections to the AMD, IDT, Intel, EPF, and MSCC/Switchtec driver Makefiles.

## Risks
The Makefile assumes each enabled subdirectory has a valid local Makefile. Incorrect symbol names would silently skip hardware driver compilation.

## Test/Build Signals
Build matrix checks should toggle each hardware symbol and verify Kbuild enters only the expected subdirectories.
