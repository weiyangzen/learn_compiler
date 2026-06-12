# Research: sources/linux/arch/arm/lib/bitops.h

## Purpose
- Defines shared declarations, constants, or data-layout contracts used by companion ARM machine or library sources in this subset.

## Important APIs/Data Structures
- Compile-time behavior is gated by symbols including CONFIG_SMP.

## Control Flow
- There is no runtime control flow here; the file shapes compilation by defining types, offsets, and prototypes consumed by C or assembly implementation files.

## Dependencies
- Includes shared architecture or SoC headers such as asm/assembler.h, asm/unwind.h.

## Integration Points
- Integration is through direct inclusion by the platform PM, SMP, secure-monitor, or helper implementation files that need stable declarations and layout.

## Risks
- If structure layout or prototypes drift out of sync with the implementation or assembly consumers, the resulting failures usually appear as subtle runtime corruption rather than compile errors.

## Test/Build Signals
- Build signals come from successful inclusion in the companion sources and, where applicable, generated-offset users that assume exact field placement.
