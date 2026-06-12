# Research: sources/linux/arch/arm/mach-spear/spear.h

## Purpose
This header defines the physical and virtual address map constants used across SPEAr3xx, SPEAr6xx, and SPEAr13xx platform code. It is the directory’s main MMIO location catalog.

## Important APIs/Data Structures
Important items include virtual and physical bases for UART, SSP, DMA, system-control, misc, SCU, L2CC, SRAM, and several family-specific peripheral groups such as `SYS_LOCATION`, `VA_SCU_BASE`, `VA_MISC_BASE`, and `VA_SPEAR_SYS_CTRL_BASE`. The file is structured by family-specific `#if` blocks.

## Control Flow
There is no runtime control flow, but preprocessor control flow selects which address definitions are visible for the configured family. Consumers then use these constants for direct MMIO mapping or fixed virtual-address access.

## Dependencies
It depends on `asm/page.h` and on the architecture-family configuration symbols that gate different sections. Many other files in the directory rely on these constants to agree on shared register locations.

## Integration Points
`restart.c`, `misc_regs.h`, `platsmp.c`, `spear13xx.c`, and the machine setup files all consume these addresses. It is the shared address foundation beneath nearly every SPEAr platform helper.

## Risks
The file is large and family-multiplexed, so it is easy to use the wrong address constant on the wrong SoC family. Since these are raw MMIO addresses, such mistakes become runtime hardware corruption rather than compiler errors.

## Test/Build Signals
Build signals include consistent compilation across family configs. Runtime validation is broad: any successful MMIO access path in the SPEAr platform code depends on these mappings being right.
