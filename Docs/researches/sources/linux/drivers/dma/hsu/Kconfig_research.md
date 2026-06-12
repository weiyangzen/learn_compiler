# Research: sources/linux/drivers/dma/hsu/Kconfig

## Purpose
This Kconfig fragment defines the configuration switches for the High Speed UART DMA driver family: the core HSU DMA engine and its PCI transport wrapper.

## Important APIs/data structures
- `config HSU_DMA`: tristate option for the core DMA engine.
- `select DMA_ENGINE`
- `select DMA_VIRTUAL_CHANNELS`
- `config HSU_DMA_PCI`: tristate option for the PCI wrapper, gated by `HSU_DMA && PCI`.

## Control flow
- There is no runtime control flow in this file.
- Build-time flow is straightforward: enabling `HSU_DMA` makes the core driver available and automatically pulls in DMAEngine plus virtual-channel support; enabling `HSU_DMA_PCI` additionally builds the PCI wrapper on PCI-capable kernels.

## Dependencies
- Kconfig symbols `DMA_ENGINE`, `DMA_VIRTUAL_CHANNELS`, and `PCI`.
- Implementation files [hsu.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/hsu.c) and [pci.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/pci.c).

## Integration points
- Feeds the build rules in [Makefile](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/Makefile).
- Encodes the architectural split between a reusable DMA core and an optional PCI discovery layer.

## Risks
- `HSU_DMA` has no explicit prompt/help text in this fragment, so discoverability depends on surrounding Kconfig context.
- Since `HSU_DMA_PCI` depends on `HSU_DMA`, selecting the wrapper without the core is impossible by design; that is correct, but it also means packaging mistakes show up only at config time.

## Test/build signals
- Successful `.config` resolution with `HSU_DMA=y/m` should also enable virtual-channel support.
- `HSU_DMA_PCI` only appears when PCI support is enabled, which is the main gating signal for its wrapper code.
