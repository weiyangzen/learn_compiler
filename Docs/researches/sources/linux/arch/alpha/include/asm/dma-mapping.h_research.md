# Research: sources/linux/arch/alpha/include/asm/dma-mapping.h

## Purpose
This header connects Alpha to the generic DMA-mapping subsystem by exposing the architecture’s PCI DMA ops table.

## Important APIs/data structures
- `extern const struct dma_map_ops alpha_pci_ops`.
- `get_arch_dma_ops()`: inline getter returning `&alpha_pci_ops`.

## Control flow
No branching or runtime complexity beyond returning the address of the Alpha DMA-ops table.

## Dependencies
- Generic DMA-mapping core definitions for `struct dma_map_ops`.
- Alpha DMA implementation providing `alpha_pci_ops`.

## Integration points
- Used by generic DMA helpers to locate the Alpha-specific mapping implementation.

## Risks
- If `alpha_pci_ops` does not match platform capabilities, all DMA mapping on Alpha is affected.

## Test/build signals
- Build signal is resolution of `alpha_pci_ops`.
- Runtime signal is correct DMA mapping/unmapping across PCI devices.
