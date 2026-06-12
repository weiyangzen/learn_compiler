# Research: sources/linux/arch/arm/mach-at91/sam9x60.c

## Purpose
- Registers a machine descriptor for this ARM SoC family and connects device-tree matches to platform-specific hooks.

## Important APIs/Data Structures
- Machine descriptor declarations include DT_MACHINE_START(sam9x60_dt, "Microchip SAM9X60").
- Compatibility matching is driven by device-tree strings such as "microchip,sam9x60".

## Control Flow
- There is little runtime logic here beyond selecting the descriptor at boot; execution mainly flows through the callbacks or compatibility table registered in the machine block.

## Dependencies
- Direct dependencies include asm/mach/arch.h, asm/system_misc.h, generic.h.

## Integration Points
- Integrates with the ARM machine-descriptor registry and boot-time DT matching performed during architecture setup.

## Risks
- The main risk is architecture-specific behavior that is only exercised on the matching ARM core or board family.

## Test/Build Signals
- Machine descriptor presence is a build-time signal that the object is selected into the ARM platform image and available for DT matching at boot.
