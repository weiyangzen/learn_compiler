# Research: sources/linux/drivers/dma/dw/internal.h

## Purpose
- Centralizes the private declarations, transport helper prototypes, and backend selection data used across the DesignWare DMAC subsystem.
- Defines the small internal ABI that binds the common core, platform/PCI wrappers, and firmware translation helpers together.

## Important APIs/Data Structures
- Declares the common core entry points `do_dma_probe()`, `do_dma_remove()`, `do_dw_dma_on()`, `do_dw_dma_off()`, `do_dw_dma_disable()`, and `do_dw_dma_enable()`.
- Declares optional helper hooks for ACPI and OF integration, with inline stubs when those subsystems are disabled.
- `struct dw_dma_chip_pdata` packages transport-facing backend selection data: static platform data, probe/remove callbacks, chip pointer, and default master IDs.
- Provides three static backend descriptors: `dw_dma_chip_pdata` for generic DW DMAC, `idma32_chip_pdata` for Intel iDMA32, and `xbar_chip_pdata` for the xbar-equipped iDMA32 variant.

## Control Flow
- The header itself is declarative, but it drives probe control flow by letting transport drivers pick a backend descriptor and invoke its `probe` / `remove` callbacks.
- Inline stubs keep caller code simple when OF or ACPI support is compiled out.

## Dependencies
- Depends on the public `<linux/dma/dw.h>` definitions, the private register header, and backend functions implemented in `core.c`, `dw.c`, `idma32.c`, `acpi.c`, and `of.c`.
- Static platform-data structures rely on DW DMAC limits and quirk flags from the public DW DMA headers.

## Integration Points
- Included by every DW DMAC source file in this subset, making it the coordination point for backend choice and helper visibility.
- Transport wrappers store `struct dw_dma_chip_pdata` in driver data and use it again for PM and removal callbacks.

## Risks
- Backend descriptors here are effectively policy objects; changing defaults like `m_master`, `p_master`, `block_size`, or quirks changes runtime behavior across all matching devices.
- Because the same type is used by both platform and PCI wrappers, accidental mutation or lifetime issues in driver data can propagate broadly.

## Test/Build Signals
- Compile success across the full DW DMAC subtree is the primary build signal.
- Runtime validation is indirect through correct backend selection for generic, iDMA32, and xbar-capable devices.
