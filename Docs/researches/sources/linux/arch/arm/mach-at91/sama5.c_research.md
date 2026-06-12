# Research: sources/linux/arch/arm/mach-at91/sama5.c

## Purpose
- Registers a machine descriptor for this ARM SoC family and connects device-tree matches to platform-specific hooks.

## Important APIs/Data Structures
- Key C entry points include sama5_l2c310_write_sec, sama5_secure_cache_init.
- Machine descriptor declarations include DT_MACHINE_START(sama5_dt, "Atmel SAMA5"); DT_MACHINE_START(sama5_alt_dt, "Atmel SAMA5"); DT_MACHINE_START(sama5d2, "Atmel SAMA5").
- Compatibility matching is driven by device-tree strings such as "atmel,sama5"; "atmel,sama5d4"; "atmel,sama5d2".

## Control Flow
- There is little runtime logic here beyond selecting the descriptor at boot; execution mainly flows through the callbacks or compatibility table registered in the machine block.

## Dependencies
- Direct dependencies include asm/hardware/cache-l2x0.h, asm/mach/arch.h, asm/mach/map.h, asm/outercache.h, asm/system_misc.h, generic.h, sam_secure.h.

## Integration Points
- Integrates with the ARM machine-descriptor registry and boot-time DT matching performed during architecture setup.

## Risks
- The main risk is architecture-specific behavior that is only exercised on the matching ARM core or board family.

## Test/Build Signals
- Compile-time behavior depends on symbols such as CONFIG_OUTER_CACHE.
- Machine descriptor presence is a build-time signal that the object is selected into the ARM platform image and available for DT matching at boot.
