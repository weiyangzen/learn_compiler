# Research: sources/linux/arch/arm/boot/dts/nuvoton/Makefile

## Purpose
Defines the DTB targets for Nuvoton NPCM7xx BMC boards and the older WPCM450-based Supermicro platform.

## Important APIs/Data Structures
Uses `dtb-$(CONFIG_ARCH_NPCM7XX)` for several NPCM730/750 boards and `dtb-$(CONFIG_ARCH_WPCM450)` for one WPCM450 board.

## Control Flow
The file conditionally appends targets for two different Nuvoton families depending on which architecture symbols are enabled.

## Dependencies
Depends on the listed Nuvoton DTS files and on generic ARM DT build rules.

## Integration Points
This makefile integrates both current-generation BMC boards and an older legacy platform within one Nuvoton vendor subtree.

## Risks
Multi-family vendor manifests can hide stale coverage for one branch while the other remains active. Because these are management-controller boards, failures may show up late in platform validation workflows.

## Test/Build Signals
Build output should include the listed `nuvoton-*` DTBs when their family configs are enabled. Absent or broken artifacts point to DTS drift or misconfigured architecture gating.
