# Research: sources/linux/drivers/dma/dw-edma/Makefile

## Purpose
- Defines how the DesignWare eDMA core, optional debugfs backends, and PCIe glue are assembled by kbuild.
- Splits the common eDMA implementation from the PCIe-specific front-end while conditionally adding debugfs sources.

## Important APIs/Data Structures
- `dw-edma-objs` aggregates `dw-edma-core.o`, `dw-edma-v0-core.o`, `dw-hdma-v0-core.o`, and optional debugfs objects.
- `dw-edma-$(CONFIG_DEBUG_FS)` gates `dw-edma-v0-debugfs.o` and `dw-hdma-v0-debugfs.o`.
- `obj-$(CONFIG_DW_EDMA)` and `obj-$(CONFIG_DW_EDMA_PCIE)` map Kconfig symbols to final objects.

## Control Flow
- During build evaluation, enabling `CONFIG_DW_EDMA` produces the common `dw-edma.o` composite object.
- If `CONFIG_DEBUG_FS` is enabled, the debugfs helper objects are folded into that composite object.
- Enabling `CONFIG_DW_EDMA_PCIE` additionally builds the standalone PCIe front-end object.

## Dependencies
- Depends on Kconfig selecting `DW_EDMA`, `DW_EDMA_PCIE`, and optionally `DEBUG_FS`.
- Assumes the referenced source files remain in sync with this object list.

## Integration Points
- Expresses the source-level decomposition of the eDMA subsystem: shared core plus backend-specific register implementations plus optional observability helpers.
- Couples the debugfs feature toggle directly to backend-specific source inclusion.

## Risks
- Wrong object composition here can produce missing-symbol link failures or silently exclude backend support.
- The shared-object approach means backend registration symbols must remain linked whenever the core expects them.

## Test/Build Signals
- Successful kbuild under combinations of `DW_EDMA`, `DW_EDMA_PCIE`, and `DEBUG_FS` is the main signal.
- Link failures mentioning debugfs or backend registration helpers would immediately point back to this object list.
