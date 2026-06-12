# Research: sources/linux/drivers/dma/dma-axi-dmac.c

## Purpose
This file implements the Analog Devices AXI-DMAC controller as a DMAEngine provider. It supports one DMA channel with hardware- or software-managed scatter-gather, cyclic transfers, interleaved/2D transfers, and peripheral DMA vectors, adapting behavior based on IP version and discovered hardware capabilities.

## Important APIs/data structures
- `struct axi_dmac`: top-level device with MMIO base, IRQ, clock, DMAEngine device, and one `struct axi_dmac_chan`.
- `struct axi_dmac_chan`: per-channel `virt-dma` state plus direction, bus widths/types, max length, alignment masks, and capability flags (`hw_sg`, `hw_cyclic`, `hw_partial_xfer`, `hw_2d`, `hw_cyclic_hotfix`).
- `struct axi_dmac_desc`: software descriptor containing cyclic flags, completion counters, partial-transfer bookkeeping, and a flex-array of `struct axi_dmac_sg`.
- `struct axi_dmac_hw_desc`: hardware scatter-gather descriptor layout.
- `axi_dmac_start_transfer()`, `axi_dmac_transfer_done()`, `axi_dmac_interrupt_handler()`: core submission/completion path.
- Prep callbacks for slave SG, peripheral DMA vectors, cyclic, and interleaved DMA.

## Control flow
- `axi_dmac_probe()` allocates device state, resolves IRQ/MMIO/clock, reads IP version, obtains channel configuration either from hardware registers or DT child nodes, initializes `virt-dma`, detects hardware capabilities by probing writable registers, sets DMA mask and DMAEngine properties, optionally validates OF coherence support, registers the DMAEngine device with devm cleanup, registers OF DMA translation by channel ID, requests the IRQ, and creates a debug-friendly regmap.
- Descriptor prep functions allocate a software descriptor plus coherent hardware SG table:
  - `axi_dmac_prep_slave_sg()` and `axi_dmac_prep_peripheral_dma_vec()` split long buffers into aligned segments of at most `max_length`.
  - `axi_dmac_prep_dma_cyclic()` creates a ring of segments and loops the last hardware descriptor back to the first.
  - `axi_dmac_prep_interleaved()` uses 2D mode when available, otherwise collapses into a single linear transfer.
- `axi_dmac_issue_pending()` enables the controller, enables SG mode if supported, and starts submission from the `virt-dma` queue.
- `axi_dmac_get_next_desc()` coordinates interaction between queued work and any active cyclic transfer, including the `DMA_PREP_LOAD_EOT` convention used to replace a cyclic stream cleanly.
- `axi_dmac_start_transfer()` assigns hardware transfer IDs, programs addresses/lengths or SG pointer registers, sets flags for cyclic/partial-reporting behavior, and writes `START_TRANSFER`.
- IRQ handling reads and clears pending bits. `AXI_DMAC_IRQ_EOT` drives `axi_dmac_transfer_done()`, which handles partial-transfer dequeueing, cyclic callbacks, residue computation for partial completions, descriptor retirement, and decisions about starting the next transfer. `AXI_DMAC_IRQ_SOT` is used for queue-space-available notifications on SG hardware.
- `axi_dmac_terminate_all()` disables the controller, clears active and queued descriptors, and frees them through `virt-dma`.

## Dependencies
- DMAEngine core, local `"dmaengine.h"` helpers, and `virt-dma`.
- ADI AXI common version register definitions.
- OF DMA controller framework, clock framework, regmap, coherent DMA allocation, and standard MMIO/IRQ services.
- DT binding constants from `<dt-bindings/dma/axi-dmac.h>`.

## Integration points
- Platform driver `dma-axi-dmac` matches `adi,axi-dmac-1.00.a`.
- OF DMA controller registration uses `of_dma_xlate_by_chan_id`, reflecting the single-channel model.
- Exposes `DMA_SLAVE`, `DMA_CYCLIC`, and `DMA_INTERLEAVE`; peripheral and memory direction are derived from the synthesized bus configuration.
- Uses `dmaenginem_async_device_register()` for devm-managed DMAEngine lifecycle.
- Supports coherent-DMA validation against hardware capability bits when the DT marks the node coherent.

## Risks
- The driver dynamically infers hardware capability by probing writable registers; unexpected IP variants could misreport support.
- Cyclic-to-noncyclic transition is subtle and depends on `DMA_PREP_LOAD_EOT`; misused client flags will cause descriptors to be discarded.
- Partial-transfer residue handling only works in non-SG paths; SG hardware skips residue computation here.
- The `hw_cyclic_hotfix` path fully toggles controller enable on older IPs to flush prefetched data, which is a compatibility workaround with hardware-version assumptions.
- Descriptor prep uses `GFP_NOWAIT`/`GFP_ATOMIC` in several paths, so allocation failure under pressure is a realistic runtime outcome.

## Test/build signals
- Probe explicitly validates hardware/DT coherency alignment, addressability, and bus-type consistency.
- Runtime warnings are emitted when non-EOT descriptors are queued behind cyclic transfers or partial segments cannot be matched by ID.
- The driver advertises residue granularity as descriptor-level and sets `max_sg_burst = 31`, which are concrete client-visible properties to verify.
