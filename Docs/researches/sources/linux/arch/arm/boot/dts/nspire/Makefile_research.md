# Research: sources/linux/arch/arm/boot/dts/nspire/Makefile

## Purpose
Declares the ARM DTB targets for TI-Nspire-related handheld calculator platforms.

## Important APIs/Data Structures
Uses `dtb-$(CONFIG_ARCH_NSPIRE)` to list `nspire-cx.dtb`, `nspire-tp.dtb`, and `nspire-clp.dtb`.

## Control Flow
All three board DTBs become build targets when `CONFIG_ARCH_NSPIRE` is enabled.

## Dependencies
Depends on the three Nspire DTS sources and the generic ARM DTC build flow.

## Integration Points
This file is the platform manifest for the Nspire subtree, exposing handheld-specific boards to the common ARM DT build system.

## Risks
The manifest is simple, so risks center on stale target names or missing newer variants. Small specialty platforms also tend to receive less broad build coverage.

## Test/Build Signals
Expected outputs are the three `nspire-*` DTBs whenever the NSPIRE architecture is selected.
