# Research: sources/linux/arch/arm/mach-omap1/soc.h

## Purpose
Provides a very small compatibility shim for OMAP1 SoC-related includes, bridging local OMAP1 code to legacy hardware and IRQ definitions.

## Important APIs/data structures
- Includes `hardware.h`, `irqs.h`, and `<asm/irq.h>`.
- The file itself declares no functions or structures.

## Control flow
None. It is a header-only aggregation point.

## Dependencies
Depends entirely on the included OMAP hardware and IRQ headers.

## Integration points
Used by several OMAP1 sources such as PM, timer, serial, and SRAM code to centralize SoC include selection. The top comment indicates it is a temporary staging point until a generic `omap1-soc.h` can replace it.

## Risks
The main risk is architectural debt: it is a placeholder compatibility header rather than a stable interface. Because it simply re-exports lower-level headers, include-order assumptions may leak through.

## Test/build signals
Its success signal is compilation of dependent sources. There is no runtime behavior to test directly.
