# Research: sources/linux/arch/arm/boot/dts/hpe/Makefile

## Purpose
Registers the HPE GXP-based BMC DTB in the ARM build.

## Important APIs/Data Structures
Contains a single `dtb-$(CONFIG_ARCH_HPE_GXP)` assignment for `hpe-bmc-dl360gen10.dtb`.

## Control Flow
The board DTB is built only when `CONFIG_ARCH_HPE_GXP` is enabled.

## Dependencies
Depends on the HPE board DTS file and the generic ARM DTS build flow.

## Integration Points
This file is a minimal vendor hook that connects the HPE GXP BMC platform into the larger ARM DTB target graph.

## Risks
One-board manifests are easy to neglect; if the DTS file is renamed or additional HPE boards appear, this file must be updated manually or the build matrix stays incomplete.

## Test/Build Signals
A successful build should emit `hpe-bmc-dl360gen10.dtb` under GXP-enabled configurations. Failure is usually attributable to the DTS source rather than the makefile.
