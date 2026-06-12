# Research: sources/linux/arch/arm/mach-omap2/cm2_54xx.h

## Purpose
This auto-generated header defines the OMAP54xx `CM_CORE` base address, instance offsets, and clockdomain offsets for the main core CM block.

## Important APIs/Data Structures
Key macros are `OMAP54XX_CM_CORE_BASE`, `OMAP54XX_CM_CORE_REGADDR(inst, reg)`, core instance offsets such as `OMAP54XX_CM_CORE_GPU_INST` and `OMAP54XX_CM_CORE_L3INIT_INST`, and clockdomain offsets like `OMAP54XX_CM_CORE_CORE_L4PER_CDOFFS` and `OMAP54XX_CM_CORE_GPU_GPU_CDOFFS`.

## Control Flow
There is no executable logic. This header is pure register metadata.

## Dependencies
It relies on OMAP address translation macros from the surrounding platform code. Consumers include OMAP5 clockdomain descriptions and PRCM backends.

## Integration Points
It complements `cm1_54xx.h`: CM1 covers `CM_CORE_AON`, while this header covers `CM_CORE`. Consumers use both to map OMAP5 clockdomain objects and backend register accesses to the correct physical block.

## Risks
The split between `CM_CORE_AON` and `CM_CORE` is a recurring source of confusion. Wrong use of these offsets would target the wrong PRCM block even though the code compiles. Errors in the various `L3MAIN`, `L4PER`, or `CUSTEFUSE` offsets could also misdescribe domain topology.

## Test/Build Signals
The main signal is successful compilation of OMAP5 clock-management code. Runtime validation comes from correct module access and stable OMAP5 idle or suspend behavior.
