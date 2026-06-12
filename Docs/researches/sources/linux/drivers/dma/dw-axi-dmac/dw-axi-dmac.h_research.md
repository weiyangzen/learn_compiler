# Research: sources/linux/drivers/dma/dw-axi-dmac/dw-axi-dmac.h

## Purpose
- Defines the internal register map, bitfields, descriptor layouts, and state structures for the DesignWare AXI DMAC platform driver.
- Acts as the private contract between `dw-axi-dmac-platform.c` and the underlying hardware programming model.

## Important APIs/Data Structures
- Runtime structures include `struct dw_axi_dma_hcfg`, `struct axi_dma_chan`, `struct dw_axi_dma`, `struct axi_dma_chip`, `struct axi_dma_desc`, and `struct axi_dma_chan_config`.
- Hardware descriptor structures are `struct axi_dma_lli` and `struct axi_dma_hw_desc`, which mirror the linked-list item format consumed by the controller.
- Inline conversion helpers `vd_to_axi_desc()`, `vc_to_axi_dma_chan()`, and `dchan_to_axi_dma_chan()` provide the object mapping used throughout the driver.
- The bulk of the file is the private register and bitfield catalog for common registers, per-channel registers, APB sideband registers, transfer-type enums, widths, burst sizes, and interrupt bits.

## Control Flow
- This header has no runtime execution, but it defines the data layout and symbolic constants that drive every configuration, submission, IRQ, and PM path in the platform driver.
- The control flow encoded here is primarily structural: prep helpers populate `axi_dma_lli`, start helpers program `CH_*` and `DMAC_*` registers using these offsets, and IRQ handlers interpret `DWAXIDMAC_IRQ_*` bits defined here.

## Dependencies
- Depends on kernel DMA Engine types, `virt-dma`, device and clock types, and generic bit macros.
- Assumes hardware register semantics from the Synopsys AXI DMAC databook and any SoC-specific APB extension block.

## Integration Points
- Included directly by `dw-axi-dmac-platform.c`; field layout changes must stay synchronized with every caller there.
- Encodes the ABI between firmware-provided hardware capabilities and the runtime logic that interprets channel counts, master counts, burst lengths, and register-map style.

## Risks
- Wrong offsets or bit positions here would corrupt every hardware interaction while still compiling cleanly.
- Struct packing in `axi_dma_lli` is hardware-visible, so any layout drift is a real DMA descriptor ABI break.
- The register-map duality for 8-channel versus wider controllers and CFG/CFG2 variants makes this header particularly sensitive to subtle SoC differences.

## Test/Build Signals
- Compile success for the platform driver is the immediate build signal.
- Runtime signals are indirect: correct IRQ decoding, successful descriptor execution, and correct residue/completion behavior all depend on these constants remaining accurate.
