# Research: sources/linux/arch/arm/mach-omap2/cm2_44xx.h

## Purpose
This auto-generated header defines OMAP44xx CM2 base addressing, instance offsets, and clockdomain offsets for the second CM block. It supports the OMAP4 split-CM architecture where multiple domains live outside CM1.

## Important APIs/Data Structures
The API is macro-based: `OMAP4430_CM2_BASE`, `OMAP44XX_CM2_REGADDR(inst, reg)`, instance offsets such as `OMAP4430_CM2_CORE_INST`, `OMAP4430_CM2_DSS_INST`, and `OMAP4430_CM2_L4PER_INST`, and many `*_CDOFFS` constants for per-clockdomain register blocks.

## Control Flow
No executable flow exists here. The header is used as an addressing table.

## Dependencies
It depends on the surrounding OMAP platform headers for address translation macros. It is consumed by `cminst44xx.c` and OMAP4-family clockdomain description files.

## Integration Points
`cminst44xx.c` uses the instance offsets to access OMAP4 CM2 registers. Clockdomain descriptions also embed these offsets in `.cm_inst` and `.clkdm_offs` fields. It therefore ties the generic clockdomain layer to the CM2 physical layout.

## Risks
The file contains many adjacent offsets within the core CM2 block, so mix-ups between `L3_1`, `L3_2`, `DUCATI`, `SDMA`, and `MEMIF` are plausible and would misroute register accesses. The split-CM design also means consumers must choose CM1 vs CM2 correctly.

## Test/Build Signals
No tests are present. Build success in OMAP4 CM code is the first signal. Runtime validation comes from correct OMAP4 clockdomain and module operations across CM2-hosted domains.
