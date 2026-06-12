# Research: sources/linux/include/linux/soc/pxa/cpu.h

## Purpose
Defines PXA CPU identification predicates for PXA2xx, PXA27x, PXA3xx, and PXA93x families and specific variants.

## Important APIs/Data Structures
Macros test CPUID/PVR values for PXA210, PXA250, PXA255, PXA25x, PXA27x, PXA300, PXA310, PXA320, PXA930, PXA935, PXA2xx, PXA3xx, and PXA93x. Public `cpu_is_*()` macros wrap internal tests and compile to zero when the relevant family is disabled.

## Control Flow
Platform and peripheral code calls predicates during initialization to select register offsets, clock behavior, or errata workarounds.

## Dependencies
Depends on ARM CPU identification state and PXA machine config symbols.

## Integration Points
PXA clock, memory, pinctrl, board, and peripheral drivers rely on this file for silicon identification.

## Risks
Predicates compile out under disabled configs, so some paths may not be compile-tested. Variant IDs must remain accurate because older PXA drivers use these checks for critical quirks.

## Test/Build Signals
Build signals include PXA25x/PXA27x/PXA3xx/PXA93x combinations. Runtime signals include predicates matching hardware and variant-specific initialization working.
