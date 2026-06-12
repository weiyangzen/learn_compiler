# Research: sources/linux/arch/mips/bmips/dma.c

## Purpose
Provides the BMIPS DMA cache-synchronization hook needed by the architecture DMA path.

## Important APIs/Data Structures
- Key functions: `arch_sync_dma_for_cpu_all()`

## Control Flow
The file is intentionally small and centers on `arch_sync_dma_for_cpu_all()`, which supplies the BMIPS-specific cache-sync behavior.

## Dependencies
- Headers: `<linux/types.h>`, `<linux/dma-map-ops.h>`, `<asm/bmips.h>`, `<asm/io.h>`
- Representative call dependencies: `arch_sync_dma_for_cpu_all()` -> `boot_cpu_type()`, `unlikely()`, `__raw_readl()`, `__raw_writel()`

## Integration Points
This is an arch hook used by generic DMA code rather than a standalone subsystem.

## Risks
- The main risk is tight coupling to board or SoC-specific assumptions with limited self-validation in the file itself.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
