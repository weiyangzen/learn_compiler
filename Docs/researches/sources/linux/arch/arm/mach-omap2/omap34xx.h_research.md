# Research: sources/linux/arch/arm/mach-omap2/omap34xx.h

## Purpose
Defines OMAP34xx/AM33xx-era physical base addresses for the L3/L4 buses and several major peripherals, especially PRCM, SDRC/GPMC, ISP, USB, mailbox, and security blocks.

## Important APIs/Data Structures
- Interconnect bases: `L4_34XX_BASE`, `L4_WK_34XX_BASE`, `L4_PER_34XX_BASE`, `L4_EMU_34XX_BASE`, `L3_34XX_BASE`.
- OMAP3430/34xx physical base constants for PRCM, SDRC, SMS, GPMC, SCM/CTRL, interrupt controller, ISP/MMU, USB, SmartReflex, mailbox, and security accelerators.
- `L4_WK_AM33XX_BASE` is also defined here for AM33xx mapping reuse.

## Control Flow
Header only. It serves as a physical-address catalog for OMAP3-family and related code.

## Dependencies
- No direct includes; intended to be pulled into platform mapping and device setup code.

## Integration Points
- `iomap.h` and `io.c` derive virtual mappings and early base initialization from these definitions.
- Peripheral subsystems such as ISP, USB, and mailbox code elsewhere depend on the constants.

## Risks
- Cross-family reuse such as `L4_WK_AM33XX_BASE` in an OMAP34xx header can confuse maintenance.
- The file intentionally keeps only base defines here, so consumers needing derived register offsets must coordinate with other headers.

## Test/Build Signals
- Header-only with validation through successful mapping and device access on OMAP3-related platforms.
