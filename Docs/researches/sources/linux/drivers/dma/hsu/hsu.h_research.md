# Research: sources/linux/drivers/dma/hsu/hsu.h

## Purpose
This header defines the HSU DMA register map, descriptor/container types, and MMIO helpers shared by the HSU core driver and its PCI wrapper.

## Important APIs/data structures
- Register offsets and bitfields for `HSU_CH_SR`, `HSU_CH_CR`, `HSU_CH_DCR`, FIFO sizing, descriptor address/size slots, and status/control bits.
- `struct hsu_dma_sg`: compact address/length pair copied from the caller’s scatterlist.
- `struct hsu_dma_desc`: virt-dma descriptor wrapper, transfer direction, SG array, total length, active slot count, and status.
- `struct hsu_dma_chan`: `virt_dma_chan`, MMIO register base, hardware config (`dma_slave_config`), direction, and currently active descriptor pointer.
- `struct hsu_dma`: DMAEngine device plus channel array and channel count.
- Conversion helpers `to_hsu_dma_desc`, `to_hsu_dma_chan`, `to_hsu_dma`, and simple `readl/writel` wrappers.

## Control flow
- No executable control flow lives here.
- `hsu.c` uses the constants to program descriptor slots and interpret IRQ status.
- `pci.c` includes the header so it can call into the core with the correct `hsu_dma_chip`/channel expectations.

## Dependencies
- Linux core headers plus `<linux/dma/hsu.h>` for the transport-facing `struct hsu_dma_chip`.
- Local `virt-dma` header from `../virt-dma.h`.

## Integration points
- Serves as the internal contract for [hsu.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/hsu.c) and [pci.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/pci.c).
- Encodes the hardware limit `HSU_DMA_CHAN_NR_DESC = 4`, which shapes the restart logic in the core driver.

## Risks
- Register semantics are tightly coupled to errata handling in `hsu.c`; changing bit definitions would break IRQ classification.
- `struct hsu_dma_desc` stores a raw SG copy rather than owning DMA mappings, so callers must present already-mapped scatterlists.

## Test/build signals
- Correct compilation of [hsu.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/hsu.c) and [pci.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/hsu/pci.c) is the main signal.
- The header’s minimal helper surface makes it a stable dependency boundary between core and transport code.
