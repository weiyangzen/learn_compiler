# Research: sources/linux/drivers/dma/owl-dma.c

## Purpose
This file implements the Actions Semi Owl SoC DMA engine. It multiplexes many virtual DMA clients onto a smaller set of physical channels, uses DMA pool-backed linked-list items (LLIs) to program hardware, and supports memcpy, slave SG, and cyclic DMA.

## Important APIs and Data Structures
- `struct owl_dma_lli`: one hardware-linked descriptor node stored in DMA pool memory.
- `struct owl_dma_txd`: virtual DMA descriptor wrapper containing a `virt_dma_desc`, a list of LLIs, and a cyclic flag.
- `struct owl_dma_pchan`: physical hardware channel state with register base and current owning virtual channel.
- `struct owl_dma_vchan`: virtual DMA channel wrapping `virt_dma_chan`, current physical channel, active tx descriptor, cached slave config, and request line ID.
- `struct owl_dma`: controller state containing the registered `dma_device`, MMIO base, clock, global lock, LLI pool, IRQ, arrays of physical and virtual channels, and SoC ID.
- `owl_dma_cfg_lli()`: programs one hardware LLI based on transfer direction, bus width, DRQ line, and SoC-specific descriptor layout.
- `owl_dma_issue_pending()`, `owl_dma_phy_alloc_and_start()`, `owl_dma_start_next_txd()`: bridge virt-dma queued work onto a physical channel.
- `owl_dma_interrupt()`: clears global and per-channel interrupt state, completes the active virtual descriptor, and either starts the next queued descriptor or frees the physical channel.
- `owl_dma_probe()`: creates physical/virtual channel arrays, IRQ, DMA pool, and registers both dmaengine and OF translation.

## Control Flow
- Probe reads `dma-channels` and `dma-requests` from DT, maps registers, acquires the clock, requests one IRQ, initializes physical channel register bases and virt-dma virtual channels, creates a DMA pool for LLIs, enables the clock, registers the DMA device, and registers an OF DMA translator.
- Preparation paths allocate an `owl_dma_txd`, allocate one or more LLIs from the DMA pool, program each LLI through `owl_dma_cfg_lli()`, chain them with `owl_dma_add_lli()`, and hand the descriptor to virt-dma with `vchan_tx_prep()`.
- `owl_dma_prep_memcpy()` splits large copies into frame-sized LLIs up to `OWL_DMA_FRAME_MAX_LENGTH`.
- `owl_dma_prep_slave_sg()` creates one LLI per SG segment and rejects frame lengths beyond hardware maximum.
- `owl_prep_dma_cyclic()` builds a ring of LLIs and explicitly closes the loop by linking the last node to the first.
- `device_issue_pending` checks the virt-dma pending list; if no physical channel is attached it allocates one under the controller lock and starts the next descriptor.
- Starting a descriptor waits for the physical channel to become idle, programs link-list mode registers and interrupt control, enables the corresponding global interrupt bit, and asserts the start register.
- IRQ handling clears pending bits, works around missed global interrupts by checking per-channel state, then for each affected physical channel completes the active descriptor, starts the next one if queued, or detaches the physical channel.
- Termination tears down the physical channel, frees the active descriptor, drains virt-dma queues, and releases all descriptor memory.

## Dependencies
- `virt-dma` framework for queued virtual descriptors and channel helpers.
- Platform bus, OF DMA helpers, DMA pool allocator, DMAEngine core, MMIO, clock framework, and tasklets through virt-dma internals.
- Device tree match data for `actions,s500-dma`, `actions,s700-dma`, and `actions,s900-dma`.

## Integration Points
- Registers `DMA_MEMCPY`, `DMA_SLAVE`, and `DMA_CYCLIC` capabilities.
- Uses `of_dma_controller_register()` and a one-cell translator that maps a DT request line ID (`drq`) onto any available virtual slave channel.
- Exposes `device_config`, `device_pause`, `device_resume`, `device_terminate_all`, `device_issue_pending`, `device_tx_status`, and prep callbacks.
- Physical/virtual channel split means clients only see virtual channels while hardware ownership is assigned dynamically.

## Risks
- The probe path sets `od->dma.directions = BIT(DMA_MEM_TO_MEM)` even though slave and cyclic prep paths exist; this may intentionally under-advertise or may confuse capability-based clients.
- `owl_dma_pause()` assumes `vchan->pchan` exists and does not guard a no-channel state before touching hardware.
- Physical-channel allocation is first-fit under a global lock with no fairness or priority.
- The interrupt path contains a missed-IRQ workaround, which signals known fragility in global versus per-channel pending-bit behavior.
- Descriptor lifetime spans virt-dma lists plus DMA pool LLIs; leaks or double-frees would cross multiple ownership layers.

## Test/Build Signals
- Probe logs the discovered `dma-channels` and `dma-requests`.
- The driver uses `subsys_initcall(owl_dma_init)`, so registration occurs early in boot.
- Registration requires successful DMA pool creation; failures log specific pool-allocation messages.
- OF controller registration and matching are explicit, making DT boot coverage the main integration signal.
