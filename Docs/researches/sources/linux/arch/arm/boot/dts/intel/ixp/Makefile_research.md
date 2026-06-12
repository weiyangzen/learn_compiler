# Research: sources/linux/arch/arm/boot/dts/intel/ixp/Makefile

## Purpose
Defines the DTB set for Intel IXP4xx network and appliance platforms.

## Important APIs/Data Structures
Uses a single `dtb-$(CONFIG_ARCH_IXP4XX)` list containing many `intel-ixp4*x-*` board DTBs across IXP42x, IXP43x, and IXP46x variants.

## Control Flow
When `CONFIG_ARCH_IXP4XX` is enabled, the whole set of listed appliance/router/NAS board DTBs becomes part of the DT build.

## Dependencies
Depends on the associated board DTS files and on the generic ARM Kbuild DTC rules.

## Integration Points
This leaf makefile is the full IXP4xx coverage manifest beneath `dts/intel`. It connects legacy Intel network-processor boards into the modern DTB build system.

## Risks
Legacy board collections are prone to bit-rot because hardware is old but the list is long. A flat manifest offers no built-in validation that the set is complete or non-duplicated.

## Test/Build Signals
A successful DT build under `CONFIG_ARCH_IXP4XX` should emit the full set of listed `intel-ixp*` artifacts. Missing files or DTS syntax regressions appear as normal DTB build failures.
