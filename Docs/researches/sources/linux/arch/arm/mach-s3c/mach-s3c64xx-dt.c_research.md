# Research: sources/linux/arch/arm/mach-s3c/mach-s3c64xx-dt.c

## Purpose
IO mapping for shared system controller IP. FIXME: Make remaining drivers use dynamic mapping.

## Important APIs/Data Structures
- functions: s3c64xx_dt_map_io
- data structures: map_desc

## Control Flow
The main callable path is organized around s3c64xx_dt_map_io. Registration hooks such as S3C6400_DT connect the file into kernel init or machine-description dispatch. Initialization first establishes static MMIO mappings and only then performs SoC identification or peripheral registration against those virtual addresses.

## Dependencies
- include dependencies: <asm/mach/arch.h>, <asm/mach/map.h>, <asm/system_misc.h>, "cpu.h", "map.h", "s3c64xx.h"
- depends on ARM machine-description infrastructure from `asm/mach/arch.h`

## Integration Points
- init or machine hooks: S3C6400_DT

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.

## Test/Build Signals
- Boot-time signals include the machine matching correctly, devices probing, and board-specific resources appearing without registration errors.
- Early failures usually show up as boot hangs, bad register reads, or peripheral probe errors because this code sits near MMIO setup.
