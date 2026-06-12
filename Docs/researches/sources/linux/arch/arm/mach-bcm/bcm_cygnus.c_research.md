# Research: sources/linux/arch/arm/mach-bcm/bcm_cygnus.c

## Purpose
- Registers a machine descriptor for this ARM SoC family and connects device-tree matches to platform-specific hooks.

## Important APIs/Data Structures
- Machine descriptor declarations include DT_MACHINE_START(BCM_CYGNUS_DT, "Broadcom Cygnus SoC").
- Compatibility matching is driven by device-tree strings such as "brcm,cygnus".

## Control Flow
- There is little runtime logic here beyond selecting the descriptor at boot; execution mainly flows through the callbacks or compatibility table registered in the machine block.

## Dependencies
- Direct dependencies include asm/mach/arch.h.

## Integration Points
- Integrates with the ARM machine-descriptor registry and boot-time DT matching performed during architecture setup.

## Risks
- The main risk is architecture-specific behavior that is only exercised on the matching ARM core or board family.

## Test/Build Signals
- Machine descriptor presence is a build-time signal that the object is selected into the ARM platform image and available for DT matching at boot.
