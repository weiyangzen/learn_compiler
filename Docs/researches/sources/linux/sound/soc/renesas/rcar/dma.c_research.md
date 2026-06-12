# Research: sources/linux/sound/soc/renesas/rcar/dma.c

## Purpose
`dma.c` provides R-Car audio DMA integration. It selects between normal DMAEngine channels and Audio DMAC peri-peri transfers, computes hardware DMA addresses, wires DMA pseudo-modules into DAI streams, and supports fallback to SSI PIO mode when DMA is unavailable.

## Important APIs/Data Structures
- `struct rsnd_dma_ctrl` stores Audio DMAC-PP base resources and allocation counters.
- `struct rsnd_dma` wraps a DMA pseudo-module, source/destination modules, addresses, and either DMAEngine or DMAC-PP state.
- `rsnd_dma_probe()` initializes global DMA control and maps `audmapp` where supported.
- `rsnd_dma_attach()` allocates and connects a DMA module.
- `rsnd_dmaen_ops` handles DMAEngine prepare/start/stop/cleanup/pointer.
- `rsnd_dmapp_ops` handles Audio DMAC peri-peri start/stop/quit and debugfs.

## Control Flow
Probe skips Gen1 control allocation, allocates `rsnd_dma_ctrl` for Gen2+, maps `audmapp` except on Gen4, and initializes a dummy memory module for debug names. When a module asks for DMA, `rsnd_dma_alloc()` derives the data path from memory through SRC/CTU/MIX/DVC/SSI(U), chooses DMAC-PP if both source and destination modules exist or normal DMA otherwise, initializes a pseudo-module, verifies or assigns channels, computes source/destination addresses, and connects the DMA module into the stream. Runtime prepare opens DMAEngine channels outside the spinlocked trigger path, start configures slave addresses/widths and triggers DMA, stop stops DMA or disables DMAC-PP, and cleanup releases channels.

## Dependencies
DMA depends on Linux DMAEngine, OF DMA, PCM DMAEngine helpers, `gen.c` physical address lookup, SSI/SSIU/SRC/DVC/MIX/CTU topology, and per-module `.dma_req` callbacks. Device-tree DMA channels are resolved from module child nodes using fixed indexes.

## Integration Points
SSI, SRC, and DVC probe paths call `rsnd_dma_attach()`. Core handles `-EAGAIN` from DMA allocation by falling back to PIO. `rsnd_preallocate_pages()` uses `io->dmac_dev` recorded by DMA channel probing for IPMMU-aware buffer allocation. Debugfs can dump DMAC-PP channel registers.

## Risks
DMA address formulas are SoC-generation-specific and contain unsupported cases such as SSI9 BUSIF4-7 on Gen2-style addressing and non-SSI0 Gen4. Returning `-EAGAIN` changes the whole stream topology through fallback, so partial probe/remove state must remain consistent. Normal DMA channel probing requests and releases a channel early, then reopens it later, so DMA provider availability can change. Mono bus width handling rejects unsupported physical widths.

## Test/Build Signals
Build should cover both Gen4-without-PP and Gen2/Gen3 PP paths. Runtime tests should exercise memory-to-SSI, SSI-to-memory, SRC-involved, DVC/CMD-involved, and DMAC-PP paths; unavailable DMA should show PIO fallback. Pointer reporting, DMA channel release on cleanup, mono 8/16/32-bit widths, and debugfs DMAC-PP register dumps are key validation signals.
