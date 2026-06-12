# Research: sources/linux/drivers/dma/hsu/Makefile

## Purpose
This Makefile maps the HSU DMA Kconfig symbols to object files, separating the core DMA engine from the PCI wrapper.

## Important APIs/data structures
- `obj-$(CONFIG_HSU_DMA) += hsu_dma.o`
- `hsu_dma-objs := hsu.o`
- `obj-$(CONFIG_HSU_DMA_PCI) += hsu_dma_pci.o`
- `hsu_dma_pci-objs := pci.o`

## Control flow
- No runtime control flow exists here.
- Build flow is:
  - `CONFIG_HSU_DMA` builds `hsu.o` into module/object `hsu_dma`.
  - `CONFIG_HSU_DMA_PCI` builds `pci.o` into `hsu_dma_pci`.

## Dependencies
- Kconfig symbols defined in [Kconfig](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/Kconfig).
- Source files [hsu.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/hsu.c) and [pci.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/pci.c).

## Integration points
- The split matches the code architecture: `hsu.c` exports reusable probe/IRQ helpers, while `pci.c` discovers the device and wires interrupts.
- Consumers or platform wrappers could reuse the core object independently of PCI if another transport were added later.

## Risks
- The separation means loading only `hsu_dma` does not discover hardware by itself; integrators must also build/load a transport-specific wrapper such as `hsu_dma_pci` when targeting PCI hardware.

## Test/build signals
- Successful object linkage confirms Kconfig-to-source mapping is correct.
- If `CONFIG_HSU_DMA_PCI` is enabled without link errors, it implies the exported symbols from `hsu.c` match the wrapper’s expectations.
